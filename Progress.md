[TBA] 
# 위키정리를 꾸준히 합시다

## [17/08/22]
### connect with MySQL
![](https://github.com/jshagold/Backend-2017summer-/blob/master/image/mysql.PNG?raw=true)  
var connection => mysql연결  
* .createConnection(); .connect(function(){}); console.log(""); 사용
* DB 생성까지 진행.


## [17/08/23]
### DB
* DB 테이블구성.
- user, post, comment, post_comment, find_job, find_job_comment, category, vote, tbl_select, tbl_select_user
* 사용 query문  
create table 테이블명 ( ... );  
_id(attribute명) int(데이터타입) not null auto_increment(자동적으로 증가시켜줌), primary key (_id) (테이블 key값을 정해준다.)  
foreign key(user_id) references user(_id) (다른테이블의 key값을 가져오는것)  
=> foreign key(만든 attribute) references 다른테이블(다른테이블에서 가져올 attribute)

### node.js
[app.js]  
![](https://github.com/jshagold/Backend-2017summer-/blob/develop/image/08_23_app.PNG?raw=true)

* routes/sign_up파일연동. => var userRouter = require('./routes/sign_up')  
//app.js와 같은 폴더 안에 있다면 './'로 시작해야 파일을찾는다. 상위폴더면 '../'  
[connect.js]  
![](https://github.com/jshagold/Backend-2017summer-/blob/feature/db/image/08_23_mysql_connect.PNG?raw=true)  
* mysql에 connect하는파일  
* module.exports = connection으로 다른파일에서 이 파일을 불러올수있다.  
[sign_up.js]  
![](https://github.com/jshagold/Backend-2017summer-/blob/feature/db/image/08_23_sign_up.PNG?raw=true)  
* 회원가입 파일
* 데이터를 json파일로 받아와서 query문을 사용해 db에 입력
* router.post('/주소',function(req,res,next){})
* connection.query('쿼리문',function(){} //function은 콜백함수이다.)  
  
  
[tip]  
* 크롬 앱'postman'을 써서 테스트해볼수있다.
* draw.io에서 순서도나 db그림을 그려본다(밑작업)
* DB에 익숙해지면 ORM(Object Relational Mapping)을 써보는게 좋다.  



## [17/08/24]
### node.js
[app.js, routes]
![](https://github.com/jshagold/Backend-2017summer-/blob/develop/image/index.PNG?raw=true)  
하위폴더의 파일들을 route하는 index파일생성.


### DB
데이터를 DB에 입력하게함
create table tablename ();

## [17/09/01]
  
### DB  
  
1. 테이블 값 입력=> 'insert into'
ex) connection.query('insert into 테이블이름 (column이름1, column이름2, ...) values (?,?,...)', [?1,?2,...], function(){})  
  
  
2. 테이블에서 특정한 값 찾아오기=> 'where'
ex) connection.query('select 찾는이름 from 테이블이름 where 해당이름 = ?', [해당값], function(){})  
테이블에서 해당이름이 해당값일때의 찾는이름을 가져온다.
  
  
3. 테이블삭제=> 'delete'  
ex) 'delete fromt 테이블이름'  
connection.query('delete from 테이블이름 where 해당이름 = ?',[해당값],function(){})  
해당이름이 해당값인 테이블을 삭제한다. 
  
  
4. 테이블 합치기=> 'join (추가할 테이블이름) on (같은 key값)'  
테이블 이름 변경해서 보여주기=> 'as'  
ex) select로 name, title, content를 보여주고싶을때    
테이블구성 =>  
[tablename:find_job  column:name, category_id, user_id]  
[tablename:category  column:name, title, id]  
[tablename:user  column:name, content, id]  
query문 =>  
'select find_job.name, category.name as author, title, content from find_job  
join category on find_job.category_id = category.id join user on find_job.id = user.id'  


5. select로 값을 받으면 [rows어쩌고{값:"", 값2:"", ....}] 형태로 출력이 된다.  
그래서 'var u_id = result[0]._id' 같은 형태로 값을 꺼내온다.  
  
  
![](https://github.com/jshagold/Backend-2017summer-/blob/develop/image/08_23_mysql_connect.PNG?raw=true)  
connection파일을 따로 만들어서 require로 호출하게 함.(중복방지)  
  
### node.js  
[app.js]  
![](https://github.com/jshagold/Backend-2017summer-/blob/develop/image/session%20setting.PNG?raw=true)  
session기본세팅.  
secret은 암호화 패턴이다. 아무값이나 넣으면 된다.  
  
[sign_in]  
![](https://github.com/jshagold/Backend-2017summer-/blob/develop/image/sign_in.PNG?raw=true)  
password가 올바르게 입력되었으면 session에 email과 name을 저장하게 한다.  
(sess.username = data['email'] sess.name = result[0].name)  
  
  
[find_people/posts]  
* postman이라는 크롬앱을 이용하면 테스트해보기 편하다.  
![](https://github.com/jshagold/Backend-2017summer-/blob/develop/image/postman.PNG?raw=true)  
  
  
* 글 목록을 받아오고 글을 삭제하는 함수 (getlist, delete)  
![](https://github.com/jshagold/Backend-2017summer-/blob/develop/image/posts%20getlist,%20delete.PNG?raw=true)  
list를 받아올때 반복문으로 forEach를 사용. 배열에 값을 넣을땐 '배열이름.push(값)'  
  
* 글을 하나 보여주는 함수 (get)  
![](https://github.com/jshagold/Backend-2017summer-/blob/develop/image/posts%20get.PNG?raw=true)  
  
# 위키정리를 꾸준히 합시다


[HOME](https://github.com/jshagold/Backend-2017summer-/wiki)