# 동대문 Deep Learning 스터디
**동대문 딥러닝 스터디 위키에 오신 것을 환영합니다!**

시작하시기 전에 시스템 환경 구축과 머신러닝을 위한 필수 Packages를 설치해야하하기 때문에, 다음을 숙지하시기 바랍니다. 

<br>

## Pip를 사용하여 TensorFlow를 설치합니다

시스템 환경 설정
- pip 19.0이후
- Ubuntu 16.04이후
- MacOS 10.12.6 (Sierra)이후
- Windows 7이후

## 1. 시스템에 Python개발 환경을 설치합니다

시스템 환경에 이미 Python이 설치되었는지 확인합니다.

```
$ python3 --version
$ pip3 --version
$ virtualenv --version
```

Package들이 이미 설치되었으면, 다음 단계로 넘어가도 됩니다. 

```
$ sudo apt update
$ sudo apt install python3-dev python3-pip
$ sudo pip3 install -U virtualenv  # system-wide install
```

## 2. 가상개발환경을 구축합니다 (적극 권장)

(venv)이름을 가진 새로운 가상 환경을 구축합니다.
```
$ virtualenv --system-site-packages -p python3 ./(venv)
```

Shell에 맞게 가상환경을 활성화합니다
```
$ source ./(venv)/bin/activate
```

pip업데이트를 한 후, 가상환경에 설치된 package리스트를 확인합니다.
```
(venv) $ pip install --upgrade pip
(venv) $ pip list
```

추후에 가상환경을 나가기 위하여
```
(venv) $ deactivate
```

## 3. TensorFlow Pip Package를 설치합니다.

```
(venv) $ pip install --upgrade tensorflow
```