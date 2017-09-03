### 스터디 진행 - 이주원

## 공부 책
1. XML : XML 프로그래밍: 체계적으로 배우는 XML 원리와 응용, 한빛아카데미 (ISBN: 979-11-5664-181-0)

## 2017-09-03
### XML 문법 기초

![20170903-01](https://raw.githubusercontent.com/Mulgist/JaramStudy2017Fall_GitgubWiki_Images/master/Images/20170903-01.PNG)

[XML 파일 예시]


XML의 구조는 선언부, 주석으로 되어 있다.

1. XML 선언부
XML 선언부는 아래와 같은 서식을 따른다. 선언부 선언 시 version 속성은 필수이며 encoding, standalone은 선택 표현이고 "<?xml"로 시작해야 하며 공백이 있어서는 안된다.

```{.xml}
<?xml version="버전" encoding="문자 코드" standalone="yes / no" ?>
```

2. XML 요소(Element) 및 속성(Attribute)
XML 요소는 XML 문서 내에 데이터를 표현하기 위한 태그 정의와 데이터를 말한다. XML 속성은 정보나 데이터를 표현하기 위한 방법이다.
요소를 만들 때 여는 태그가 있으면 닫는 태그도 있어야 하고 여는 태그는 <요소명>, 닫는 태그는 </요소명> 으로 자세한 것은 아래의 형식을 보자.

```{.xml}
<element1>데이터</element1>
<element2 attribute="속성값">데이터</element2>
<element3 attribute1="속성값" attribute2="속성값">데이터</element3>
```

![20170903-02](https://raw.githubusercontent.com/Mulgist/JaramStudy2017Fall_GitgubWiki_Images/master/Images/20170903-02.PNG)

[안드로이드의 레이아웃 xml 예제 (구조만 보자.)]
