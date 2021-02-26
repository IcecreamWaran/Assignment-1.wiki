# วิธีการติดตั้ง Jenkins  
1.ดาวน์โหลด Jenkins จาก https://www.jenkins.io/download/  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J.PNG | width=500px]]  
  
2.ทำการติดตั้ง และ กด Next  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J1.PNG | width=500px]]  
          
3.เลือก location ที่จะทำการติดตั้ง และ กด Next  
    
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J2.PNG | width=500px]]  
  
4.เลือก Run service as LocalSystem และ กด Next  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J3.PNG | width=500px]]  
  
5.กด Test Port  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J4.PNG | width=500px]]  
  
6.เมื่อ Test Port ผ่านแล้ว ให้กด Next  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J5.PNG | width=500px]]  
  
7.เลือก Java jdk เป็น Version 11 แล้วกด Next  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J6.PNG | width=500px]]  
      
8.กด Next  
   
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J7.PNG | width=500px]]  
  
9.กด Install  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J8.PNG | width=500px]]  
  
10.รอ Jenkins ติดตั้งให้สำเร็จ  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J10.PNG | width=500px]]  
  
11.กด Finish  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J11.PNG | width=500px]]  
  
12.เข้าไปเอา password ในที่อยู่ตามลิงค์สีแดงมาใส่ในช่อง password จากนั้นกด Continue  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J12.PNG | width=500px]]  
  
13.เลือกติดตั้ง Install suggested plugins  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J13.jpg | width=500px]]  
  
14.รอ plugin จนสำเร็จทุกตัว  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J14.PNG | width=500px]]  
  
15.กรอกข้อมูลส่วนตัวให้ครบ เพื่อทำการสมัครเข้าใช้งาน Jenkins และกด Save and Continue  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J15.PNG | width=500px]]  
  
16.กด Save and Finish  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J17.PNG | width=500px]]  
  
17.กด Start using Jenkins  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J18.PNG | width=500px]]  
  
18.เข้ามาที่หน้าเว็บ Jenkins ของเรา  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/J19.PNG | width=500px]]  
  
# วิธีการ Pull code จาก GitHub ด้วย Jenkins  
  
1.ไปที่ Manage Jenkins เลือก Manage Plugins  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/1.jpg | width=500px]]  
  
2.เลือก Available ค้นหา "Github Pull Request Builder" และทำการติดตั้ง  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/2.jpg | width=500px]]  
  
3.กด Restart Jenkins และทำการเข้าสู่ระบบอีกครั้ง  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/3.jpg | width=500px]]  
  
4.ไปที่ configuration และกด Add เลือก Jenkins  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/4.jpg | width=500px]]  
  
5.ทำการ Add Credential ใส่ username และ password ของ Github จากนั้นกด Add  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/5.jpg | width=500px]]  
  
6.เมื่อทำการ Add Github สำเร็จจะขึ้นดังนี้ และกด Save  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/6.jpg | width=500px]]  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/7.jpg | width=500px]]  
  
7.กลับมาที่ Job ที่ได้สร้างไว้และไปที่ configure  
   
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/8.jpg | width=500px]]  
  
8.ใน General เลือก Github Project และ เพื่ม url Remote Repository Github ของเราที่ได้สร้างไว้เข้าไป  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/9.jpg | width=500px]]  
  
9.ใน Source Code Manager ให้เลือก Git และ เพิ่ม url Remote Repository .git ของเรา จากนั้นเลือก Credentialของตัวเอง  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/10.jpg | width=500px]]  
  
10.ใน Build Triggers ให้เลือก Github pull request builder และกด Save  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/11.jpg | width=500px]]  
  
#  วิธีการ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python  
  
1.ไปที่ Manage Jenkins เลือก Manage Plugin  
   
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/11.PNG | width=500px]]  
  
2.ไปที่ Installed ทำการดาวน์โหลด Python Plugin  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/22.PNG | width=500px]]  
  
3.ไปที่ Project ของเรา เลือก Configure -> Build กด Add build step และเลือก Execute python script  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/33.PNG | width=500px]]  
  
#  วิธีทำให้ Jenkins ทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application  
  
1.ไปที่ Manage Jenkins เลือก Manage Plugin  
   
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/11.PNG | width=500px]]  
  
2.ไปที่ Installed ทำการดาวน์โหลด Robot Framework Plugin  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/44.PNG | width=500px]]  
  
3.ไปที่ Project ของเรา เลือก Configure -> Build กด Add build step และเลือก Publish Robot Framework test results  
  
[[https://github.com/IcecreamWaran/Assignment-1/blob/master/image_jenkins/55.PNG | width=500px]]