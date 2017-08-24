[TBA]

## [17/08/22]
### connect with MySQL
![](https://github.com/jshagold/Backend-2017summer-/blob/master/image/mysql.PNG?raw=true)
* .createConnection(); .connect(function(){}); console.log(""); 사용

* DB 생성까지 진행.


## [17/08/23]
### [DB]
* DB 테이블구성.
- user, post, comment, post_comment, find_job, find_job_comment, category, vote, tbl_select, tbl_select_user
* 사용 query문
- create table 테이블명 ( ... );
- _id(attribute명) int(데이터타입) not null auto_increment(자동적으로 증가시켜줌),
- primary key (_id) (테이블 key값을 정해준다.)
- foreign key(user_id) references user(_id) (다른테이블의 key값을 가져오는것)  
=> foreign key(만든 attribute) references 다른테이블(다른테이블에서 가져올 attribute)

