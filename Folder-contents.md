### [/routes/find_people]
* 구인게시판  
[/posts.js]
* category, 제목, 본문, 장소(latitude, longitude), 시간(start_time, end_time)를 post한다. (개인메세지, 투표는 예정)
* 글번호, category, 제목, 본문, 장소(latitude, longitude), 시간(start_time, end_time), 글쓴이를 get한다.
* 글의 list를 get한다. 
### [/routes/free_board]
* 자유게시판
* 제목, 본문, 비밀번호를 입력받는다.
* 제목, 본문, 아이디를 출력한다.
### [/routes/profile]
* 프로필 db폴더.
* 이름, 이메일을 출력해준다.
### [/routes/sign]
* 로그인, 회원가입 db폴더.
* 이름, 비밀번호, 전화번호 또는 학번, 이메일을 입력받는다.(sign up)
* 이메일, 비밀번호를 입력받고 세션에 email, name을 저장한다.(sign in)