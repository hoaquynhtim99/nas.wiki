```
apt update
apt install coturn -y
```

Tạo chứng chỉ SSL:

```
mkdir -p /etc/turnserver/ssl
cd /etc/turnserver/ssl
openssl genpkey -algorithm RSA -out turn_server_pkey.pem
openssl req -new -x509 -key turn_server_pkey.pem -out turn_server_cert.pem -days 3650 -subj "/C=VN/ST=BinhDinh/L=QuiNhon/O=MyHome/OU=House/CN=domain.com/emailAddress=webmaster@domain.com"
chown turnserver:turnserver /etc/turnserver/ssl/*
```

Config ở đây /etc/turnserver.conf, chỉnh một số thông số như sau:

```
external-ip=SERVER_PUBLIC_IP
relay-ip=SERVER_LOCAL_IP
listening-port=3478
tls-listening-port=5349
listening-ip=SERVER_LOCAL_IP
fingerprint
lt-cred-mech
user=YOUR_USERNAME:YOUR_PASSWORD
realm=YOUR_DOMAIN
no-multicast-peers
max-bps=3145728
no-cli
cert=/etc/turnserver/ssl/turn_server_cert.pem
pkey=/etc/turnserver/ssl/turn_server_pkey.pem
```

Với cấu hình bên trên TURN Server sẽ mở với tài khoản YOUR_USERNAME và mật khẩu YOUR_PASSWORD, chỉ nên phục vụ mục đích thử nghiệm.  
Để triển khai an toàn hơn cần chuyển sang Short-Term Credentials chẳng hạn sử dụng JWT.

Bỏ `lt-cred-mech`, đổi pass user cho nó không đoán được và thêm:

```
use-auth-secret
static-auth-secret=YOUR_MINIMUM_32_CHARS_PRIVATE_KEY
```

