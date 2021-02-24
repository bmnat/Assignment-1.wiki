Welcome to the Assignment-1 wiki!
Welcome to the Assignment-1 wiki!
# ขั้นตอนการติดตั้ง Jenkins ที่สามารถ รันไฟล์ .py และ automate test ผ่าน robot framework ได้

เริ่มจาก Download ไฟล์สำหรับเริ่ม Service Jenkins ก่อนที่ [Jenkins](https://jenkins.io/download/) 

![ขั้นที่ 1](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/1.PNG)
> 1. ทำการ Install Jenkins


![ขั้นที่ 2](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/2.PNG)
> 2. เลือก Path ที่ต้องการติดตั้ง Jenkins

![ขั้นที่ 3](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/3.PNG)
> 3. เลือก Run service as localSystem

![ขั้นที่ 4](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/4.PNG)
> 4. เลือกPort เป็น 8080 แล้วกด Test Port 

![ขั้นที่ 5](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/5.PNG)
> 5. เลือก Path ของ Java ที่ติดตั้งอยู่บนเครื่อง (แนะนำเป็น JDK-11)

![ขั้นที่ 6](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/6.PNG)
> 6. ได้ดั่งรูป กด Next

![ขั้นที่ 7](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/7.PNG)
> 7. เมื่อเสร็จแล้วทำการกด install ก็จะได้ Jenkins บนเครื่อง

![ขั้นที่ 8](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/8.PNG)
> 8. รอ Jenkins install

![ขั้นที่ 9](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/9.PNG)
> 9. Installed

![ขั้นที่ 10](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/10.PNG)
> 10. จากนั้นต้อง Unlock Jenkins โดยการไปนำAdminstrator Password ตาม Path

![ขั้นที่ 11](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/11.PNG)
> 11. ไปตาม Path จากภาพก่อนหน้า แล้วนำ Adminstrator Password 

![ขั้นที่ 12](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/12.PNG)
> 12. กรอก Adminstrator password ลงที่ช่อง แล้วกด Continue

![ขั้นที่ 13](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/13.PNG)
> 13. เลือก Install suggested plugins

![ขั้นที่ 14](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/14.PNG)
> 14. รอติดตั้ง plugins

![ขั้นที่ 15](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/15.PNG)
> 15. เมื่อติดตั้ง plugins เสร็จจะมีหน้ามาให้เรา Registor 

![ขั้นที่ 16](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/16.PNG)
> 16. จากนั้น create URL เลือกตามที่ Jenkins แนะนำมาเลย 

![ขั้นที่ 17](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/17.PNG)
> 17. Jenkins พร้อมใช้งาน

![ขั้นที่ 18](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/18.PNG)
> 18. หน้า dashboard ของ Jenkins 

### มาเริ่มใช้งาน Jenkins กัน!!

![ขั้นที่ 19](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/19.PNG)
> > สร้าง item บน jenkins

### มาลองรัน Python บน Jenkins กันเถอะ
* สร้าง ไฟล์ .py ไว้บน githup
> > > print("Hi Jenkins")
 
* จากนั้น เลือกเมนู configuration ฝั่งซ้ายมือ
![repo](https://github.com/bmnat/Assignment-1/blob/main/robotframework/Repoconfig.PNG)
> > > ใส่ link Repocity ของ github ที่เราต้องการทำงาน

![runpycmd](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/22.PNG)
> > > ใส่ command ของไฟล์ .py ที่ต้องการรัน

![build](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/21.PNG)
> > > กด build now

![console](https://github.com/bmnat/Assignment-1/blob/main/image_jenkins/23.PNG)
> > > จะได้ผลลัพธ์ของผลรัน

### นอกจากนี้ยังสามารถใช้วิธีดังกล่าว automate test ผ่าน robot Framework ได้อีกด้วย 

> ![](https://github.com/bmnat/Assignment-1/blob/main/robotframework/runjen.PNG)
