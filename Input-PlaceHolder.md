# Input PlaceHolder

placeholde 속성은 `HTML5` 에서 지원됩니다. 

HTML4 버전에서 사용하기 위하여 jquery로 처리합니다. 

그냥 placeholder 값을 jquery 에서 처리해버리자. 

``` Javascript
$(function(){
	  var inputs = $("input[name]");
	  inputs.each(function(){		  
	    var input = $(this);
	    var ph;
	    var nameAttr = input.attr('name');
	    if(nameAttr == 'searchKeywordVal'){
	    	ph = '검색어 입력';	    
	    }else if(nameAttr == 'loginId'){
	    	ph = '아이디 입력';
	    }else if(nameAttr == 'loginPasswd'){
	    	ph = '비밀번호 입력';
	    }else{
	    	ph = '';
	    }
	    input.val(ph);
	    input.attr('placeholder', ph);
	    if(input[0].type  == "password") {
	      input.data("ispassword", "true");
	      input[0].type = "text";
	    }
	    input.focus(function(){
	      var input = $(this);
	      if(input.val() == ph){
	        input.val("");
	        if(input.data("ispassword") == "true"){
	          input[0].type = "password";
	        }
	      }
	    });
	    input.blur(function(){
		  	var input = $(this);
			if(input.val() == ""){
				input.val(ph);
				if(input[0].type  == "password") {
				  input.data("ispassword", "true");
				  input[0].type = "text";
				}
			}
		});
	  });
});
```


--- 
`이하 사용 안함`
``` javascript
$(function(){
	  var inputs = $("input[data-placeholder]");
	  inputs.each(function(){
	    var input = $(this);
	    input.val(input.attr("data-placeholder"));
	    if(input[0].type  == "password") {
	      input.data("ispassword", "true");
	      input[0].type = "text";
	    }
	    input.focus(function(){
	      var input = $(this);
	      if(input.val() == input.attr("data-placeholder")){
	        input.val("");
	        if(input.data("ispassword") == "true"){
	          input[0].type = "password";
	        }
	      }
	    });
	    input.blur(function(){
    	var input = $(this);
	      if(input.val() == ""){
	    	input.val(input.attr("data-placeholder"));
	    	if(input[0].type  == "password") {
	  	      input.data("ispassword", "true");
	  	      input[0].type = "text";
	  	    }
	      }
	    });
	  });
	});
```

상단의 스크립트를 공통 코드에 추가하였으며,

이를 활용하여, input 태그 안에, `data-placeholder` 속성을 추가합니다. 또한 `html5` 를 지원하기 위하여 `placeholder`의 값을 같은 값으로 설정합니다.

### example
``` HTML
<input type="text" id="searchKeywordVal" name="searchKeywordVal" 
data-placeholder="검색어 입력" placeholder="검색어 입력" />
```