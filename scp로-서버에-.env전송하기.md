ec2서버에 프로젝트를 pull받아 업로드 하는 과정에서 .env파일같이 숨김폴더인 경우에는 pull받아지지 않음     
서버에서 직접 폴더를 만들어 내용을 복사 붙여넣기 해도 되지만 __scp라는 명령어를 사용해서 로컬에서 서버로 해당 파일을 전송할 수 있음__   

로컬에서 /Desktop/AWS_키페어/market.pem인 키페어로 ubuntu@13.124.75.46인 ec2서버에 .env파일(디렉토리 작성)을 복사하여 /srv이라는 서버 폴더에 전송한다
```bash
scp -i ~/Desktop/AWS_키페어/market.pem /home/heejung/Desktop/github-upload/market/market/.env ubuntu@13.124.75.46:/srv
```