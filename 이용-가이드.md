
Modal
-----
- 클래스명에 `modal`이 들어있고, 타입에 따라 클래스명 `modal-"name"`, `modal-confirm` 또는 `modal-alert`를 추가합니다.
  > 타입마다 모달 소스코드 구조가 달라서 부득이하게 3가지 타입의 모달이 구현되었습니다.
- 활성화 시, 자바스크립트를 작동하여 클래스명에 `is-active`가 추가되고, `::before` 선택자를 활용하여 배경을 어둡게 처리합니다.
  > 불필요하게 생겨나는 태그를 최소화하기 위하여 `::before` 선택자를 활용하였습니다.

### :sparkles: Normal 기본구조
```html
<div id="changeDetails" class="modal change-details">
  <div class="dialog">
    <header class="modal-header">
      <h3>모달 제목</h3>
      <div class="close"></div>
    </header>
    <div class="modal-content">
      <div class="list">
      </div>
    </div>
    <div class="buttons">
      <button class="btn-main close" type="button">닫기</button>
    </div>
  </div>
</div>
```
- id값을 추가하면 `dataset`을 활용하여, 해당 모달이 활성화되도록 합니다.

### :sparkles: Confirm Type
 ```html
<div class="modal modal-confirm">
  <div class="dialog">
    <header class="modal-header">
      <div class="close"></div>
    </header>
    <div class="modal-content"></div>
    <div class="buttons">
      <button class="btn-cancel close" type="button">아니오</button>
      <button class="btn-submit" type="button">예</button>
    </div>
  </div>
</div>
```
- 클래스명에 `modal-confirm`를 추가합니다.
   
      
### :sparkles: Alert Type
```html
<div class="modal modal-alert">
  <div class="dialog">
    <div class="modal-content"></div>
    <div class="buttons">
      <button class="btn-submit close" type="button">확인</button>
    </div>
  </div>
</div>
```
- 클래스명에 `modal-alert`를 추가합니다.
- 다른 모달 타입과는 달리 심플한 구조로 `modal-header`와 `아니오` 또는 `취소` 버튼 등이 없습니다.