🦥 HTML
---

```html
<div class="checkbox">
  <input type="checkbox" id="status-change" name="item-status" />
  <label for="status-change">변동</label>
</div>
```
- 체크박스를 클릭하면 클래스명 `is-active`을 토글합니다.
- 스타일을 유연하게 주기 위해서 클래스명 `checkbox` 안에 체크박스 타입의 `input`과 꾸며주는 역할의 `label`을 추가합니다.

❤️‍🔥 SCSS
---
```scss
$primary-color: #7682f8;
$secondary-color: #5b54c6;

.checkbox {
  position: relative;
  user-select: none;

  input {
    position: absolute;
    opacity: 0;

    &:checked {

      + label {

        &::before {
          content: "";
          background: $primary-color;
          border-color: $primary-color;
        }

        &::after {
          content: "";
          width: 10px;
          height: 6px;
          position: absolute;
          top: 4px;
          left: 4px;
          border: 2px solid white;
          border-top: none;
          border-right: none;
          background: transparent;
          opacity: 1;
          -webkit-transform: rotate(-45deg);
          transform: rotate(-45deg);
        }
      }
    }
  }

  label {
    flex: 1 1 auto !important;
    display: flex;
    align-items: center;
    position: relative;
    padding: 0;
    transition: 0.2s color;
    cursor: pointer;

    &::before {
      content: "";
      border-radius: 3px;
      margin-right: 3px;
      width: 18px;
      height: 18px;
      border: 1px solid #ddd;
      background-color: white;
      transition: 0.2s;
    }
  }
}
```