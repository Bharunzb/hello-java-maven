launched an  instance with m7i-flex-large 
<img width="1642" height="220" alt="Screenshot 2025-10-03 184943" src="https://github.com/user-attachments/assets/6d638934-14b9-4861-9b67-f19187613fa7" />
install dependencies java 17 for both maven and jenkins 
sudo dnf install java-17-amazon-corretto -y 
copy the latest 2 links from the  jenkins.io and install jenkins
yum install jenkins -y 
systemctl start jenkins
<img width="1464" height="232" alt="Screenshot 2025-10-03 185304" src="https://github.com/user-attachments/assets/71d848e9-8142-47f9-ad49-a68ee35bef92" />
access with jenkins page with port no 8080  and public ip 
crate an account 
now install git 
yum install git -y 
git init 
install maven 
yum install maven -y 
now create a jenkins job and configure with git url 
<img width="1366" height="811" alt="Screenshot 2025-10-03 184809" src="https://github.com/user-attachments/assets/2e768744-d3bf-4d52-afa7-c1b3202a58ff" />

and build now your pom.xml is in workspace
<img width="1913" height="1079" alt="Screenshot 2025-10-03 184751" src="https://github.com/user-attachments/assets/db7e1a06-9b12-409f-8d28-bd7ee7b5907d" />
now again configure the job in build steps invoke toplevel maven targets 
give "clean package" in goals
<img width="1919" height="912" alt="Screenshot 2025-10-03 184820" src="https://github.com/user-attachments/assets/545a18d2-0d2b-4c24-ba98-acc099957fd3" />
now save and build now 
build success 
<img width="1920" height="1080" alt="Screenshot 2025-10-03 184729" src="https://github.com/user-attachments/assets/425cd5c9-271e-4323-8b78-620ccf6dbfde" />
