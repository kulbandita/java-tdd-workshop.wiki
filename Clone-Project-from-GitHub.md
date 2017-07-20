สร้างโฟลเดอร์สำหรับเก็บโค้ดที่กำลังจะ clone จาก GitHub
````
mkdir workshop
cd workshop
````

คัดลอก URL ของโค้ด แล้วใช้คำสั่ง clone
````
git clone https://github.com/kulbandita/java-tdd-workshop.git
````

เปิดโปรแกรม IntelliJ
File > Open เพื่อเปิดโฟลเดอร์ที่ clone มา

***

# Commit & Push Project

````
git status
git add .
git status
git commit -m "ข้อความ"
git push origin master
````

git status สำหรับตรวจสอบสถานะการเปลี่ยนแปลง
git add . จุด หมายถึงโค้ดทั้งหมด
git status อีกครั้ง จะเห็นสีของข้อความเปลี่ยนไป

ถ้าหาก commit ก่อนจะ add แล้ว push จะไม่มีอะไรเกิดขึ้น