# README

โปรเจกต์นี้เป็นตัวอย่างชุดโค้ดจาก GitHub Repository `suphawan202`
ใช้สำหรับทดลองใช้งานและศึกษาการทำงานของระบบภายในโปรเจกต์ เช่น โมเดล
Machine Learning หรือ API เบื้องต้น

## การติดตั้งและการ Build

1.  ดาวน์โหลดโปรเจกต์หรือใช้คำสั่ง

    ``` bash
    git clone https://github.com/sJ4k97/suphawan202.git
    ```

2.  เข้าไปในโฟลเดอร์โปรเจกต์

    ``` bash
    cd suphawan202
    ```

3.  ถ้าต้อง Build Docker ให้ใช้คำสั่ง

    ``` bash
    docker build -t suphawan202 .
    ```

## การรันโปรเจกต์

### รันแบบปกติ (ถ้ามีไฟล์ main)

``` bash
python main.py
```

### รันผ่าน Docker

``` bash
docker run --rm -p 5000:5000 suphawan202
```

จากนั้นสามารถเข้าใช้งานผ่านเบราว์เซอร์หรือส่ง request
ได้ตามที่โปรเจกต์กำหนด

## โครงสร้างโปรเจกต์ (ตัวอย่าง)

    / sup_hawan202
    |-- src/
    |-- models/
    |-- requirements.txt
    |-- Dockerfile
    |-- main.py

## ข้อควรรู้

-   ก่อนรันให้ติดตั้ง dependencies ด้วย
    `pip install -r requirements.txt`
-   ถ้าเป็น API ให้เปิดพอร์ตตรงกับที่กำหนดในโค้ด
