Franka Emika 실물 로봇 실험을 위한 setting 과정입니다.

본 문서는 아래의 참고자료를 기반으로 작성하였으며, 순서는 다음과 같습니다.

### 공식 참고자료

[Franka Emika compatible version](https://frankarobotics.github.io/docs/compatibility.html)

[Official install guide](https://frankarobotics.github.io/docs/installation_linux.html)


> **1. Required setting**
>   - `Ubuntu 20.04` (설명없음)
>   - `ros1 noetic`
>   - `libfranka >= 0.8.0`
>   - `kernel 5.9.1`
>
> **2. Getting started(작동확인)**
>
> **3. Connect ros1 <-> libfranka**


현재 연구실에서 보유한 로봇버전은 `FER > Robot system version = 4.2.0` 입니다.
4.2.0 버전에 맞는 libfranka, ros 등의 버전은 다음과 같습니다.

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/c3dc31ce-1ae5-4581-af50-74aaeb5e2d06" />

<img width="327" height="174" alt="image" src="https://github.com/user-attachments/assets/3fa7c25b-9e18-4383-a1a6-5f03a3fd517b" />


# 1) Required setting

Ubuntu 20.04 를 먼저 설치해주세요.

## ros1 noetic

## libfranka >= 0.8.0

## kernel 5.9.1

다른 버전의 Kernel을 설치하는 경우, **: (파일명 변경필요)** 가 붙은 부분에서는 버전 표기를 변경해주세요.

### Step 0. Bios 설정 확인

출처: [RT Preempt install 참고](https://github.com/veysiadn/RT_PREEMPT_INSTALL)

> Safe Boot - Disable
>
> Hyper-Threading - Disable
>
> System Management Mode - Disable
>
> Virtualization - Disable
>
> Power Management Related Settings - Disable


### Step 1. 필요한 의존성 패키지 설치
```shell
sudo apt-get update

sudo apt-get install git build-essential automake autoconf libtool pkg-config cmake linux-source bc kmod cpio flex -y

sudo apt-get install intltool autoconf-archive libpcre3-dev libglib2.0-dev libgtk-3-dev libxml2-utils zstd dwarves -y

sudo apt-get install libnuma-dev libssl-dev libtool libncurses5 libncurses5-dev autogen libudev-dev libelf-dev stress -y

sudo apt-get install kernel-package fakeroot zlib1g-dev bin86 g++ bison cpufrequtils -y
```


### Step 2. 커널 소스 및 패치 다운로드: (파일명 변경필요)

**(Step 2~4 단계에서의 실행 위치는 새로만든 커널 폴더에서 진행합니다.)**

여기서는 kernel이라는 폴더를 하나 만들었습니다.

```jsx
mkdir kernel
cd kernel
```
(Ubuntu 버전에 따라 다운로드할 파일이 다릅니다. 여기서는 Ubuntu 20.04 예시를 사용합니다.)

아래의 명령어들은 커널 소스와 RT 패치, 그리고 그들의 서명 파일을 다운로드합니다.

```bash
curl -LO https://www.kernel.org/pub/linux/kernel/v5.x/linux-5.9.1.tar.xz
curl -LO https://www.kernel.org/pub/linux/kernel/v6.x/linux-5.9.1.tar.sign
curl -LO https://www.kernel.org/pub/linux/kernel/projects/rt/5.9/older/patch-5.9.1-rt20.patch.xz
curl -LO https://www.kernel.org/pub/linux/kernel/projects/rt/5.9/older/patch-5.9.1-rt20.patch.sign
```


### Step 3. 다운로드한 xz 압축 파일들을 해제합니다.

```bash
xz -d *.xz
```

(선택사항) 파일 무결성 검증: (파일명 변경필요)

```bash
gpg2 --verify linux-5.9.tar.sign
gpg2 --verify patch-5.9-rt20.patch.sign
```

이 명령어들은 다운로드한 파일들의 무결성을 검증합니다.

### Step 4. 커널 소스 압축 해제 및 패치 적용: (파일명 변경필요)

**(Step 4~8 단계에서의 실행위치는 커널 소스 디렉토리 (linux-*) 입니다.)**

```bash
tar xf linux-5.9.tar
cd linux-5.9/
patch -p1 < ../patch-5.9-rt20.patch

**위 내용에서 파일이름을 정확하게 확인하고 실행할것!(kernel 폴더의 파일 직접확인)**
linux-5.9.1.tar
patch-5.9.1-rt20.patch
```

이 명령어들은 커널 소스를 압축 해제하고 RT 패치를 적용합니다.


### Step 5. 커널 설정

```bash
cp -v /boot/config-$(uname -r) .config
scripts/config --disable DEBUG_INFO
scripts/config --disable DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT
scripts/config --disable DEBUG_KERNEL
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_LIST
scripts/config --disable PREEMPT_NONE
scripts/config --disable PREEMPT_VOLUNTARY
scripts/config --disable PREEMPT
scripts/config --enable PREEMPT_RT
make olddefconfig #또는 make menuconfig
```

이 명령어들은 현재 사용 중인 커널 설정을 복사하고, 필요한 옵션들을 설정합니다.

### Step 6. 커널 컴파일

```bash
make -j$(nproc) deb-pkg
```

이 명령어는 커널을 컴파일하고 Debian 패키지를 생성합니다. $(nproc)는 사용 가능한 CPU 코어 수를 자동으로 감지합니다.

### Step 7. 컴파일된 커널 설치:(컴파일된 커널패키지의 이름확인 후 수정)

```bash
sudo IGNORE_PREEMPT_RT_PRESENCE=1 dpkg -i ../linux-headers-*.deb ../linux-image-*.deb

위 내용에서 파일이름을 정확하게 확인하고 실행할것(kernel 폴더의 파일 확인)

(확인한 kernel 폴더 예시)
linux-headers-5.9.1-rt20_5.9.1-rt20-1_amd64.deb
linux-image-5.9.1-rt20_5.9.1-rt20-1_amd64.deb

(적용한 코드)
sudo IGNORE_PREEMPT_RT_PRESENCE=1 dpkg -i ../linux-headers-5.9.1-rt20_5.9.1-rt20-1_amd64.deb ../linux-image-5.9.1-rt20_5.9.1-rt20-1_amd64.deb
```

### Step 8. 설치 후 확인 및 재부팅
- 커널이름 확인방법

```python
make kernelrelease # 예시 출력: 6.8.0-rt8
```

- 재부팅(부팅화면의 Advenced mode에서 RT kernel을 선택하여 부팅)을 한다음 아래 처럼 확인

```python
uname -r  # → 설치한 버전 5.9.1-rt20 또는 PREEMPT_RT 표기가 나오면 성공!
cat /sys/kernel/realtime  # → 1 이 나오면 RT 모드 활성화 되어있는 상태
```


# 1. Getting started(작동확인)

### Step 1. PC와 control box 를 랜선으로 연결

(FE robot WEB PAGE에서만 사용 시 LAN을 PC와 로봇팔 간에 연결해도 되지만, ROS환경이나 API 사용하려면 control box와 연결해야 함)

### Step 2. PC 네트워크 설정

PC 네트워크 설정에서 IPv4를 DHCP가 아닌 **Manual** 로 설정한 뒤, **`172.16.0.1`** 로 설정

172.16.0.x 로 설정해주셔야 합니다. (x는 2를 제외한 수)

### Step 3. 웹페이지 **`https://172.16.0.2`** 접속. 

(**보안 인증서 경고가 나타나면, 무시하고 접속(예: "고급" → "계속 진행"))

### Step 4. 아이디와 비밀번호 입력하여 접속.

        로봇 팔 IP : 192.168.0.1
        
        로봇 컨트롤박스 IP : 172.16.0.2
        
        Web Page ID : [연구실 notion 확인]
        
        Web Page PW : [연구실 notion 확인]
        
        해당 ID 와 PW는 로봇 팔과 컨트롤박스 동일하며, 웹 페이지 접속 후 USERS에서 추가 및 변경 가능합니다.
        
        팬이 완전이 꺼지고 재부팅을 할 수 있기 까지 시간이 소요되기 때문에  컨트롤박스의 전원을 완전히 끈 뒤, 1분 이상 기다리시고 전원 켜셔야합니다.

        
### Step 5. setting에서 activate확인하고 unlock(그림으로 표시된) 버튼 누르면 준비된 상태로 변환되어 파란불빛으로 바뀜

### Step 6. 웹페이지 내에 간단한 작동을 클릭만으로 적용해볼 수 있습니다.


# 2. Connect ros1 <-> libfranka


