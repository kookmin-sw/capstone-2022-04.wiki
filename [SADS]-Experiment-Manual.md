# SADS

Here we explain how to experiment SADS model for your experimental environment.

## Development Environment
* Laptop (Server)
* Raspberry Pi 4B (Anchor Point)
* Android Smart Phone (Tag / Attacker)

## Experiment Manual
1. Server 실행
```bash
$ python ./main.py
```

2. Anchor Point (AP) 실행
```bash
$ sudo python3 ./udp-client.py
```

3. Tag 실행
* 공개키 / 개인키 생성
* 광고 패킷 생성
* 광고 패킷 방송

4. Attacker 실행
* Tag와 동일한 식별자를 가지는 광고 패킷 생성
* 광고 패킷 방송