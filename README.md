## 🗄️ 웹 대시보드 DB 설정

웹 대시보드는 **MySQL**을 사용하여 환자 정보 및 관리자 계정을 관리합니다.

### ① MySQL 설치

```bash
sudo apt update
sudo apt install mysql-server -y
sudo systemctl start mysql
sudo systemctl enable mysql
```

### ② MySQL root 비밀번호 설정

```bash
sudo mysql
```

MySQL 콘솔에서 root 비밀번호를 설정합니다.

```sql
ALTER USER 'root'@'localhost'
IDENTIFIED WITH mysql_native_password BY '원하는 비밀번호';

FLUSH PRIVILEGES;
EXIT;
```

### ③ 데이터베이스 및 테이블 생성

프로젝트의 `schema.sql`을 실행합니다.

```bash
mysql -u root -p < src/dashboard/schema.sql
```

### ④ 웹 대시보드 관리자 계정 생성

관리자 계정에 사용할 비밀번호를 해시화합니다.

```bash
python3 -c "from werkzeug.security import generate_password_hash; print(generate_password_hash('원하는 비밀번호'))"
```

출력된 해시값을 복사한 후 MySQL에 접속합니다.

```bash
mysql -u root -p
```

관리자 계정을 생성합니다.

```sql
USE patrol_dashboard;

INSERT INTO users (username, password_hash, role)
VALUES ('admin', '해시값', 'admin');
```

> `해시값`에는 위 명령어에서 출력된 전체 해시값을 입력합니다.

### ⑤ Python 라이브러리 설치

```bash
pip3 install cryptography
pip3 install mysql-connector-python
```

### ⑥ 개인정보 암호화 키 생성

Fernet 암호화에 사용할 키를 생성합니다.

```bash
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

생성된 키는 안전하게 보관합니다.

> ⚠️ 암호화된 데이터를 복호화하려면 동일한 암호화 키가 필요합니다.

### ⑦ 서버 실행 전 환경변수 설정

MySQL 비밀번호와 암호화 키를 환경변수로 등록합니다.

```bash
export DB_PASSWORD=MySQL_비밀번호
export FIELD_ENCRYPT_KEY=암호화_키
```

매번 설정하는 것이 번거롭다면 `~/.bashrc`에 등록할 수 있습니다.

```bash
echo 'export DB_PASSWORD=MySQL_비밀번호' >> ~/.bashrc
echo 'export FIELD_ENCRYPT_KEY=암호화_키' >> ~/.bashrc

source ~/.bashrc
```

> ⚠️ 비밀번호와 암호화 키는 외부에 공개하지 않도록 주의합니다.

### ⑧ 빌드 및 서버 실행

```bash
colcon build --packages-select dashboard my_patrol
source install/setup.bash
ros2 run dashboard dashboard_server
```

웹 브라우저에서 접속합니다.

```text
http://localhost:5000
```
