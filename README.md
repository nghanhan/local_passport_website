# local_passport_website

## Cách chạy 
1. install 
```bash
npm install
```
2. Khởi động server 
```bash
node app.js 
```

### TEST API 
#### 1. Register
GET `http://localhost:3000/register`
![register](public/results/api_register.png)

#### 2. Login
GET `http://localhost:3000/login`
![login](public/results/api_login.png)

#### 3. Logout 
GET `http://localhost:3000/logout`
![logout](public/results/logout.png)

### TEST CHORME 
#### 4. Register
`http://localhost:3000/register`
Nhập username & password → submit → sang `/login`
![register](public/results/register.png)

#### 5. Login
`http://localhost:3000/login`
Nhập username & password →submit → sang `/profile`
![login](public/results/login.png)

#### 6. Profile
`http://localhost:3000/profile`
![profile](public/results/profile.png)

#### 7. Logout
Nhấn `Logout` trên trang `/proflie` → redirect về `/login`

