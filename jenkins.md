### docker 이용한 젠킨스설치
https://www.notion.so/jejucodingcamp/AWS-Lightsail-Docker-d5992b642b114adabb6c6786fd65c5fc
https://velog.io/@hong-brother/Jenkins-%EC%9E%90%EB%8F%99%EB%B0%B0%ED%8F%AC-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%EC%84%A4%EC%B9%98


### 설치후 발생한 이슈  
젠킨스가 설치된 OS가 데비안이라 생기는 이슈들  
해결 > 젠킨스 루트 권한으로 들어가서 암호 만들고 권한부여해서 apt 통한 패키지 설치  
`docker exec -it -u root jenkins /bin/bash`  
`usermod -aG sudo jenkins`  
`passwd`  
`apt update`  
`apt install sudo`  
`passwd jenkins`  

### 퓨처워닝
### norotate
`/home/webapp/spacecloud/shared/log/*.log {`
        `daily`
        `missingok`
        `rotate 7`
        `compress`
        `delaycompress`
        `notifempty`
        `create 640 webapp webapp`
	`copytruncate`
`}`