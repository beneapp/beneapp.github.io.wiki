* Input PlaceHolder

placeholde 속성은 `HTML5` 에서 지원됩니다. 

HTML4 버전에서 사용하기 위하여 jquery로 처리합니다. 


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
  });
	});
```