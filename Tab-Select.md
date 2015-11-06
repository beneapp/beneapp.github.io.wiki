# Tab Select

### 문제점
a 태그로 되어 있는 항목이, 버튼으로 표시되도록, 클래스명으로 정의 되어 있다. 
이 경우, tab 키를 사용하여, 항목 이동시에, 해당 a 태그 항목이 선택되어 있는지 여부를 확인 할 수 없다. 

### 해결
css 에 해당 a 태그가 포커스 되는 경우에, 테두리 색을 변경하여, 해당 항목이 선택되었음을 표시한다. 

``` CSS
/* for selecting Button by TAB key */
a:focus{border:1px solid #ccc;}
```

위의 내용은 `/css/style_mng_custom.css` 파일에 추가하였습니다. 

