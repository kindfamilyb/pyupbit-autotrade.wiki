pm2 명령어를 이용해서 프로세스를 실행하고 정지하고 로그조회를 할수 있는 쉘명령어를 추가 했습니다.
사용을 위해서는 리눅스에서 권한추가를 해야합니다.

```
chmod u+x start.sh
chmod u+x stop.sh
chmod u+x show_log.sh
```

```
프로그램 시작
start.sh

프로그램 정지
stop.sh

로그 조회
show_log.sh

로그파일 위치
~/.pm2/logs 
```

pm2 관련 내용들
```
참고주소
https://towardsdatascience.com/automate-your-python-script-with-pm2-463238ea0b65
https://armadillo-dev.github.io/javascript/nodejs/node-js-pm2/

pm2 
프로세스 매니저

pm2 설치 하기
npm install pm2 -g

처음 프로그램 시작하기
pm2 start bitcoinAutoTradeWithSlack.py --name "upbitAutoTrade" --interpreter python3

현재 상태 확인
pm2 list

프로그램 정지하기
pm2 stop upbitAutoTrade

프로그램 다시 시작하기
pm2 restart upbitAutoTrade

프로그램 실행 삭제하기
pm2 delete upbitAutoTrade

프로그램 로그 확인하기
pm2 logs -f upbitAutoTrade

재부팅시에도 자동으로 pm2 실행되게 하기
pm2 startup

재부팅시에 실행해놓은 프로그램 목록이 날라가지 않고 기억되도록 하기
pm2 save
```