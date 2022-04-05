🦥 HTML
---
### ✨ Basic
```html
<input type="radio" id="select-related-include-2" name="filter-related-type" checked="">
<label for="select-related-include-2">포함</label>
<input type="radio" id="select-related-match-2" name="filter-related-type">
<label for="select-related-match-2">일치</label>
<input type="radio" id="select-related-except-2" name="filter-related-type">
<label for="select-related-except-2">제외</label>
```
- `name`을 통해 서로 연결되어 있고 `input`의 `id`와 `label`의 `for`의 값이 일치합니다.

### ✨ Advanced
```html
```

❤️‍🔥 SCSS
---
```scss
$primary-color: #7682f8;
$secondary-color: #5b54c6;

input[type="radio"] {
  display: none !important;
  opacity: 0;

  + label {
    display: flex;
    align-items: center;
    margin-right: 1rem;
    cursor: pointer;

    &::before {
      content: "";
      flex: 0 0 auto;
      background: #f3f6f9;
      border-radius: 100%;
      border: 1px solid #e3e6e9;
      display: inline-block;
      width: 16px;
      height: 16px;
      position: relative;
      margin-right: 3px;
      vertical-align: middle;
      transition: all 0.2s ease;
    }

    &:empty {

      &::before {
        margin-right: 0;
      }
    }
  }

  &:is(:hover, :checked) {

    + label {

      &::before {
        border-color: $primary-color !important;
        background-color: $primary-color !important;
        box-shadow: inset 0 0 0 3px #f3f6f9;
      }
    }
  }

  &:focus {

    + label:before {
      outline: none;
    }
  }

  &:disabled {

    + label {
      cursor: auto;

      &::before {
        border-color: #b4b4b4;
        background: #f4f4f4;
      }
    }

    &:checked {

      + label {

        &:before {
          box-shadow: inset 0 0 0 2px #f4f4f4;
          border-color: #b4b4b4;
          background: #b4b4b4;
        }
      }
    }
  }
}
```