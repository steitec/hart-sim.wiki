In burst mode a device sends a value on its own, again and again, without being polled. Gateways, historians and
asset management systems often rely on it. hart-sim 0.2 supports it: three burst messages per device (commands
103-109), delivered over HART-IP as Publish messages to clients that subscribed with command 533. Every recipe
below is a real test against hart-sim 0.2.0, using its fixtures and client.

```python
import time

import pytest

from hart_sim.client import DEVICE_STATUS, PROCESS_DATA, HartTimeout
```

## How it fits together

1. The host opens a HART-IP session and **subscribes** (command 533) to process data, device status or both.
   Without a subscription the session gets no bursts at all.
2. The host **configures** a burst message: which command (108), which variables (107), how often (103), on which
   condition (104), and switches it on (109).
3. The device sends the reply of that command as a **burst frame** every period. Over HART-IP it arrives as a
   Publish message (message type 2) with its own sequence numbers, in between the normal responses.

The client keeps bursts that arrive while it waits for a response, and `wait_burst` hands them out.

## Watch a value without polling

```python
def test_watch_pressure(hart_bench):
    with hart_bench.client() as client:
        device = client.find("PT-101")
        device.subscribe(PROCESS_DATA)
        device.burst(3, 0.1)                     # command 3 every 0.1 s
        first = client.wait_burst(3, timeout=2.0)
        second = client.wait_burst(3, timeout=2.0)
        device.burst_off()
    assert first.frame.is_burst and first.frame.command == 3
    assert second.received >= first.received
```

The frame data is the normal reply of command 3: loop current, PV unit and value, SV unit and value.

## A host that notices missing bursts

A host that only waits for bursts must notice when they stop: a cable pulled, a gateway restarted. The
`burst_stop` fault pauses sending while the configuration stays as it is.

```python
def test_bursts_stop_and_come_back(hart_bench):
    with hart_bench.client() as client:
        device = client.find("PT-101")
        device.subscribe()
        device.burst(1, 0.1)
        client.wait_burst(1, timeout=2.0)

        hart_bench.devices["PT-101"].faults.inject("burst_stop")
        client.publishes.clear()
        with pytest.raises(HartTimeout):
            client.wait_burst(1, timeout=0.5)

        hart_bench.devices["PT-101"].faults.clear("burst_stop")
        assert client.wait_burst(1, timeout=2.0).frame.command == 1
        device.burst_off()
```

`client.publishes.clear()` throws away a burst that was already on its way when the fault went in.

## Send only when the value moves

With a window trigger a due burst is only sent when the first variable has moved by at least the level since the
last burst. After the maximum period it is sent anyway, so the host still knows the device is alive.

```python
def test_window_trigger(hart_bench):
    dev = hart_bench.devices["PT-101"]
    dev.pv.override(400.0)
    with hart_bench.client() as client:
        device = client.find("PT-101")
        device.subscribe()
        device.burst(1, 0.1, max_period=30, trigger=1, level=5.0)   # 1 = window
        client.wait_burst(1, timeout=2.0)                          # the first one always comes
        client.publishes.clear()
        with pytest.raises(HartTimeout):
            client.wait_burst(1, timeout=0.5)                      # PV did not move
        dev.pv.override(410.0)
        assert client.wait_burst(1, timeout=2.0).frame.command == 1
        device.burst_off()
```

Trigger modes: 0 continuous, 1 window, 2 rising (above the level), 3 falling (below), 4 on change.

## Device status bursts

Command 48 (additional device status) can be burst too. It needs the device status subscription flag. Burst
frames never acknowledge "more status available", so the polling host still sees the bit.

```python
def test_status_burst(hart_bench):
    hart_bench.devices["PT-101"].faults.inject("sensor_failure")
    with hart_bench.client() as client:
        device = client.find("PT-101")
        device.subscribe(PROCESS_DATA | DEVICE_STATUS)
        device.burst(48, 0.1)
        publish = client.wait_burst(48, timeout=2.0)
        device.burst_off()
    assert publish.frame.device_status & 0x81 == 0x81      # malfunction, PV out of limits
    assert publish.frame.data[0] & 0x01                    # sensor failure bit in command 48
```

## Bursting from the start

A profile or bench entry can switch bursts on when the bench starts. With `subscribe_all: true` the bench sends
bursts to every session, for hosts that do not know command 533.

```yaml
subscribe_all: true
devices:
  - profile: pressure
    polling_address: 0
    device_id: 1
    burst:
      - {enabled: true, command: 3, period: 0.5}
```

```python
def test_bursting_bench(hart_bench_factory):
    bench = hart_bench_factory({
        "subscribe_all": True,
        "devices": [{"profile": "pressure", "polling_address": 0, "device_id": 1,
                     "burst": [{"enabled": True, "command": 3, "period": 0.1}]}],
    })
    with bench.client() as client:
        assert client.wait_burst(3, timeout=2.0).frame.command == 3
```

Clients that match answers by sequence number only, not by message type, can mistake a Publish for a response.
Leave `subscribe_all` off for them.

## From the command line

```console
$ hart-sim serve pressure &
$ hart-sim burst PT-101 --command 3 --period 0.5
burst on: PT-101 message 0 command 3 every 0.5 s
$ hart-sim listen PT-101 --count 3
23:42:23.180 PT-101 cmd 3 loop 10.96 mA | PV 434.8 kPa | SV 23.5 degC
23:42:23.680 PT-101 cmd 3 loop 11.01 mA | PV 438.4 kPa | SV 23.5 degC
23:42:24.180 PT-101 cmd 3 loop 11.06 mA | PV 441.5 kPa | SV 23.5 degC
$ hart-sim burst PT-101 --off
burst off: PT-101 message 0
```

`listen` without `--count` runs until Ctrl-C and keeps the session alive with Keep Alive messages.

## Good to know

- The shortest period is 0.1 s (real devices mostly 0.5 s); shorter values are raised with response code 8.
- While any burst message is on, every reply of the device carries the burst bit (address bit 6).
- `delay` and `no_response` faults do not touch bursts; `sensor_failure` shows in their status.
- A client that subscribes and then stops reading its TCP connection can hold up bursts to all sessions until its
  session times out. Read what you subscribe to.
- Wireshark 4.4 decodes the Publish messages, burst frames and command 533; the CI checks that.
