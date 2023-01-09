### 1. Install MariaDB on Alpine Linux

- `apk update`
- `apk add mariadb mariadb-client vim`
    - mariadb 설치하면 생기는 디렉토리 및 파일
        - ~~`/usr/bin/mysql`~~ : 모든 mariadb commands 파일은 `/usr/bin/` 에 위치함
        - `~~/etc/mysql~~`
        - `~~/var/lib/mysql~~` : 나중에 datadir로 사용할 것임 (database directory)
- `apk -e info mariadb` : 설치된 패키지 확인
    - `apk info` : 설치한 모든 패키지 나열
    - `apk search mariadb` : 패키지 검색

### 2. MariaDB Server 실행

- my.cnf 파일 수정 (socket 생성되는 곳, data directory 설정)
- `mariadb-install-db --user=mysql` : MariaDB Knowledge Base!
    - `mariadb-install-db` 공식 문서 설명
        - maria db의 data directory를 초기화
        - 존재하지 않는 경우, mysql database에 `system tables`를 생성함
            - 이러한 table로 privileges, roles, plugins를 관리함
            - mysql 클라이언트의 `help` command에 대한 데이터 제공
        - `--bootstrap` 모드에서 MariaDB 서버 프로세스를 시작하고 명령을 전송하여 system tables와 그 내용을 생성하는 방식으로 작동함
        - `mariadbd`는 data directory에 access 해야 하므로, `mriadbd`를 실행하는 데 사용할 동일한 계정에서 `mariadb-install-db` 를 실행하거나, root로 실행하고 `--user` 옵션을 사용하여 사용자를 지정해야 함

            <img width="631" alt="2" src="https://user-images.githubusercontent.com/33301153/211249704-d01ba2e4-b852-4c04-bc2c-40edbc7f0056.png">
            
            ⇒ 생성된 데이터베이스들의 data directory (/var/lib/mysql)가 root가 아닌 mysql 소유인 것을 확인할 수 있음
            
        - 여러가지 option이 존재하는데, command option 외에 option file에서 옵션을 읽을 수 있음!
            
            ⇒ `my.cnf` 파일
            
        - option file `/etc/my.cnf`
            - `[group-name]` : option group
                - `[client-server]` : 모든 MariaDB client programs와 MariaDB server가 읽는 옵션. server와 client 간에 공통적 socket 및 port와 같은 옵션에 유용함
                - `[mysqld]` : `mysqld`가 읽는 옵션 (`mariadbd`가 읽는 옵션)
            - `!include` : 다른 옵션 파일을 포함하는 데 사용
            - `!includedir` : 지정된 디렉토리에 모든 .cnf 파일을 포함하는 데 사용할 .cnf 있음
        
        [mysql_install_db 공식 문서](https://mariadb.com/kb/en/mysql_install_db/)
        
        [MariaDB 10.4.6부터 mariadb-install-db는 mysql_install_db에 대한 심볼릭 링크](https://runebook.dev/ko/docs/mariadb/mysql_install_db/index)
        
    - `/etc/my.cnf` 파일
        
        ```bash
        # /etc/my.cnf
        # This group is read both both by the client and the server
        # use it for options that affect everything
        [client-server]
        socket=/tmp/mysql.sock
        
        # This group is read by the server
        [mysqld]
        # basedir=/usr
        datadir=/var/lib/mysql
        # default는 ./data 생성되는듯??
        # mariadbd-safe로 실행하면 default가 /var/lib/mysql임 ㄷㄷ
        
        # ip binding 필요함
        
        # Disabling symbolic-links is recommended to prevent assorted security risks
        symbolic-links=0
        
        # include all files from the config directory
        !includedir /etc/my.cnf.d
        ```
        
        - `datadir` : 데이터베이스가 저장되는 곳
        - `basedir` : usr 디렉토리 아래에서 mariadb 바이너리를 찾아라!
        - `/run/` : root 소유임 (user만 write 권한이 있음)
            
             ⇒ 그래서 소켓 파일을 `/tmp` 디렉토리 사용 (othter도 write 권한이 있음) socket을 만들기 위해
            
    - my.cnf 수정 없이  `mariadb-install-db --user=mysql` 커맨드 실행한 default 결과
        - `./data/` 현재 위치에 data directory 생성됨
        - socket 파일은 생성 안 됨!
            - `mariadbd --user=mysql --datadir='./data'` 하면 `/run/mysqld/mysqld.sock` 생성되면서 실행됨!
        
- `mariadbd --user=mysql` : socket 생성됨!!! (my.cnf에서 설정한 `/tmp/mysql.sock` 로 생성됨)
    - [ERROR] Aborting : `Please consult the Knowledge Base to find out how to run mysqld as root!`        
        <img width="740" alt="0" src="https://user-images.githubusercontent.com/33301153/211249915-eabef869-2626-4881-a03d-57f4d76eac85.png">
        
        mysqld 패키지를 설치하면서 mysql user를 임시로 생성함 
        
        root로 실행했을 경우에 보안 문제가 발생할 수 있기 때문에
        
        user로 로그인은 불가능하지만 실행시킬 수 있음!
        
        `cat /etc/passwd` 
        
        `/sbin/nolongin` 에 있는 user들은 `system user`이고, 로그인 불가능한 유저들임!
        
        `add user -S [user_name]` : 시스템 유저 생성
        
        +) 서버를 리슨하는 소켓
        
        소켓이 바인드를 함 (ip 요청 대기 : 로컬호스트 기다리고 있음? → wordpress 컨테이너에서 요청을 기다려야 하는데 그럼 통신이 불가능함!)
        
        ⇒ my.cnf  파일 mysqld에 바인드를 해야 함 (ip addr 나오는 en0 주소를 넣어줘야 함)
        
    - `service mariadb start` : 이 방법으로도 서버 돌리기가 가능하지만 `service` 가…음..
- `mariadbd-safe` ⇒ 성공!………..but…
    - **몇가지 추가 안전 기능으로 mysqld를 시작하는 스크립트**
    - mysql이 crash되면 자동으로 restart
    - `**systemd` 지원하지 않는 Linux, Unix 배포판에서 myqld 시작할 때 권장하는 방법**
    - `sysVinit`에서 사용하는 `mysql.server` 초기화 스크립트는 기본적으로 `mysqld_safe`로 mysqld 시작함
    
    <img width="721" alt="1" src="https://user-images.githubusercontent.com/33301153/211249962-e73a562a-8b33-4813-8ffa-4b42d93c4b48.png">

    [mysqld_safe 공식문서](https://mariadb.com/kb/en/mysqld_safe/)
    
    ⇒ 하지만 restart하는 게 signal 무시함…. 안돼!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    

### 3. MariaDB 접속하기

- `mariadb` 실행해보면 ERROR (mysqld.sock 관련 에러)
    - `ERROR 2002 : Can't connect to local server through socket '/run/mysqld/mysqld.sock' (111)`
        
        → 111 error : symbolic link 잘못됐을 경우???????
        
        `ln -s /tmp/mysqld /run/mysqld/mysqld.sock`
        

### 4. MariaDB 설정

- root 계정 비밀번호 설정하기
    - root로 접속한 후 `ALTER USER 'root'@'localhost' IDENTIFIED BY '패스워드';`
- 유저 생성
    - `CREATE USER '유저 네임' IDENTIFIED BY '패스워드';`
- 유저의 생성과 수정 내용 바로 적용시키기
    - `FLUSH PRIVILEGES;`
    - `SELECT USER, HOST FROM mysql.user;` : 유저에 대A한 정보는 데이터베이스 명 mysql의 user 테이블에 있으며 방금 등록한 유저가 정상적으로 들어갔는지는 SELECT로 USER명과 HOST 정보만 출력해서 보면 등록된 사용자가 표시되어지는 지 확인할 수 있음
- 사용자 생성된 데이터베이스에 권한 주기
    - `GRANT ALL PRIVILEGES ON [DB명].* TO hannkim@localhost;`
    - 권한 확인 : `SHOW GRANTS FOR [사용자명]`

[Starting and Stopping MariaDB Server 공식 문서](https://mariadb.com/kb/en/starting-and-stopping-mariadb-automatically/#starting-the-server-process-manually)

[mysql.server 공식 문서](https://mariadb.com/kb/en/mysqlserver/)

[mysql_install_db 공식 문서](https://mariadb.com/kb/en/mysql_install_db/)

Q. init system이 필요 없는데 왜 서브제트에서 pid1를 요구했는가 ?

만약 컨테이너 bash나 tail -f 같은 명령어로 실제로는 background에서 서비스가 돌아가는 것을 마치 foreground로 돌아가는 것처럼 보이게 하면, 

호스트 머신에서 docker stop을 했을 때 컨테이너 전달되는 시그널이 SIGTERM (default)

컨테이너의 bash는 signal을 받고 자식에게 전달을 안해줌 (SIGIGN)? sig ignore

그래서 컨테이너가 종료가 안 되니까 호스트는 10초 뒤 sig kill을 보내게 되고,

컨테이너는 자원 정리를 못한 채로 강제 종료가 되어버림

⇒ pid1을 bash 같은 걸로 눈속임하면 안 된다! 

tini같은 애들이 signal 받았을 때 자식 프로세스에게 전달해줌! 그리고 좀비 프로세스 관리!

⇒ 대부분 데몬으로 돌아감??