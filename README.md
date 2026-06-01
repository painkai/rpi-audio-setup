# Raspberry Pi — AirPlay & Bluetooth 오디오 설정 가이드
> KEF X300A Wireless + Raspberry Pi 기준

---

## 구성 개요

```
iPhone / iPad / MacBook
    ├─ AirPlay  → RPi (shairport-sync) → USB → KEF X300A
    └─ Bluetooth (A2DP) → RPi (bluealsa) → USB → KEF X300A
```

---

## 1. AirPlay 설정 (shairport-sync)

### 설치
```bash
sudo apt install shairport-sync
```

### KEF X300A USB 장치 확인
```bash
aplay -l
# → card 2: Speaker [KEF X300A Speaker] 확인
```

### /etc/shairport-sync.conf
```conf
general = {
  name = "KEF X300A";
};

alsa = {
  output_device = "kef";          # dmix 설정 후 사용
  mixer_control_name = "Speaker";
  audio_backend_latency_offset_in_seconds = -0.15;
  audio_backend_buffer_desired_length_in_seconds = 0.2;
  audio_backend_buffer_minimum_length_in_seconds = 0.1;
};
```

### 서비스 등록
```bash
sudo systemctl enable shairport-sync
sudo systemctl start shairport-sync
```

---

## 2. ALSA dmix 설정 (AirPlay + Bluetooth 동시 사용)

shairport-sync와 bluealsa가 hw:2,0 을 공유하기 위해 필요.

### /etc/asound.conf
```conf
pcm.kef {
    type dmix
    ipc_key 1024
    slave {
        pcm "hw:2,0"
        rate 44100
        channels 2
    }
}

pcm.!default {
    type plug
    slave.pcm "kef"
}
```

---

## 3. Bluetooth 설정

### 3-1. Bluetooth 활성화
```bash
rfkill unblock bluetooth
sudo systemctl enable bluetooth
sudo systemctl start bluetooth
bluetoothctl power on
```

### 3-2. bluealsa 설치 및 설정
```bash
sudo apt install bluez bluez-alsa-utils
sudo systemctl enable bluealsa
sudo systemctl start bluealsa
```

AAC 코덱 활성화 (SBC보다 지연 감소):
```bash
sudo nano /etc/systemd/system/bluealsa.service.d/override.conf
```
```ini
[Service]
ExecStart=
ExecStart=/usr/bin/bluealsa --profile=a2dp --codec=aac
```

### 3-3. bluealsa-aplay 서비스 오버라이드
```bash
sudo systemctl edit bluealsa-aplay
```
```ini
[Service]
ExecStart=
ExecStart=/usr/bin/bluealsa-aplay -S -D kef --profile-a2dp
```

### 3-4. 자동 페어링 수락 에이전트

코드 확인 없이 자동 수락하는 Python 에이전트:

```bash
sudo nano /usr/local/bin/bt-auto-agent.py
```
```python
#!/usr/bin/env python3
import dbus
import dbus.service
import dbus.mainloop.glib
from gi.repository import GLib

class AutoAgent(dbus.service.Object):
    @dbus.service.method("org.bluez.Agent1", in_signature="", out_signature="")
    def Release(self): pass

    @dbus.service.method("org.bluez.Agent1", in_signature="os", out_signature="")
    def AuthorizeService(self, device, uuid): return

    @dbus.service.method("org.bluez.Agent1", in_signature="o", out_signature="s")
    def RequestPinCode(self, device): return "0000"

    @dbus.service.method("org.bluez.Agent1", in_signature="o", out_signature="u")
    def RequestPasskey(self, device): return dbus.UInt32(0)

    @dbus.service.method("org.bluez.Agent1", in_signature="ouq", out_signature="")
    def DisplayPasskey(self, device, passkey, entered): pass

    @dbus.service.method("org.bluez.Agent1", in_signature="os", out_signature="")
    def DisplayPinCode(self, device, pincode): pass

    @dbus.service.method("org.bluez.Agent1", in_signature="ou", out_signature="")
    def RequestConfirmation(self, device, passkey): return  # 자동 수락

    @dbus.service.method("org.bluez.Agent1", in_signature="o", out_signature="")
    def RequestAuthorization(self, device): return

    @dbus.service.method("org.bluez.Agent1", in_signature="", out_signature="")
    def Cancel(self): pass

dbus.mainloop.glib.DBusGMainLoop(set_as_default=True)
bus = dbus.SystemBus()
agent = AutoAgent(bus, "/auto/agent")
mgr = dbus.Interface(bus.get_object("org.bluez", "/org/bluez"), "org.bluez.AgentManager1")
mgr.RegisterAgent("/auto/agent", "DisplayYesNo")
mgr.RequestDefaultAgent("/auto/agent")
GLib.MainLoop().run()
```

```bash
sudo chmod +x /usr/local/bin/bt-auto-agent.py
```

서비스 등록:
```bash
sudo nano /etc/systemd/system/bt-agent.service
```
```ini
[Unit]
Description=Bluetooth Auto Accept Agent
After=bluetooth.service
Requires=bluetooth.service

[Service]
ExecStart=/usr/bin/python3 /usr/local/bin/bt-auto-agent.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl enable bt-agent
sudo systemctl start bt-agent
```

### 3-5. 블루투스 표시 이름 변경
```bash
sudo nano /etc/bluetooth/main.conf
```
```ini
[General]
Name = KEF X300A
```

이름이 안 바뀔 경우:
```bash
bluetoothctl
  system-alias "KEF X300A"
```

캐시 문제일 경우:
```bash
sudo rm /var/lib/bluetooth/*/settings
sudo systemctl restart bluetooth
```

---

## 4. 기기 관리

### 기기 신뢰 등록 (자동 재연결)
```bash
bluetoothctl
  trust [MAC주소]
```

### 자동 연결 해제 (수동 연결은 유지)
```bash
bluetoothctl
  untrust [MAC주소]
```

---

## 5. 전체 서비스 재시작 순서

```bash
sudo systemctl daemon-reload
sudo systemctl restart bluetooth
sudo systemctl restart bluealsa
sudo systemctl restart bluealsa-aplay
sudo systemctl restart bt-agent
sudo systemctl restart shairport-sync
```

---

## 6. 참고 사항

| 항목 | 내용 |
|---|---|
| KEF X300A USB 장치 | hw:2,0 |
| dmix PCM 이름 | kef |
| AirPlay 딜레이 | 구조적 한계, 음악 감상용 권장 |
| Bluetooth 딜레이 | AAC 코덱으로 완화 가능, 영상에는 부적합 |
| 영상 + 오디오 싱크 | AirPlay 사용 권장 |
| 다중 기기 연결 | 먼저 연결된 기기가 오디오 점유 |
| KEF X300A WiFi | 내장 AirPlay 충돌 방지를 위해 WiFi 연결 해제 권장 |
