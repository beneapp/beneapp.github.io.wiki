# CSS Validator

## 검증 사이트
* http://jigsaw.w3.org

## .clearFix{*zoom:1;}
> 속성 zoom는 존재하지 않는 속성입니다 : 

첫번째, zoom 속성은 오래된 IE 를 위한 속성입니다. IE6, IE7에 존재하는 렌더링 버그를 잡기 위하여 zoom:1 속성을 설정합니다. 
두번째, `*` 를 사용한 이유는 IE7 이전 버전에만 적용되도록 하기 위하여 사용합니다. 

### 참고
* https://css-tricks.com/almanac/properties/z/zoom/

## pointer-events: none;
> 속성 pointer-events는 존재하지 않는 속성입니다

이 속성은 CSS3 명세서에 없어서 메시지가 출력됩니다. 
해당 속성은 CSS3 UI draft 명세서에 있었지만, CSS4로 연기되었습니다.

### 참고
* https://lists.w3.org/Archives/Public/www-validator-css/2012Nov/0033.html

