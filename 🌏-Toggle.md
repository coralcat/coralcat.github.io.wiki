🦥 HTML
---
- 클래스명 `toggle`을 추가한 요소를 클릭하면 클래스명 `is-active`가 토글 됩니다.
- 스위치 형태로 스타일을 변경하고 싶은 경우에는 클래스명 `toggle-switch`를 추가합니다.

### ✨ Basic
```html
<div class="toggle"></div>
```

### ✨ Switch Type
```html
<div class="toggle toggle-switch"></div>
```

❤️‍🔥 SCSS
---
### ✨ Basic
```scss
.toggle {
  cursor: pointer;
}
```

### ✨ Switch Type
```scss
$primary-color: #7682f8;

.toggle {
  cursor: pointer;
}

.toggle-switch {
  overflow: hidden;
  position: relative;
  user-select: none;
  background-color: #ccc;
  height: 20px;
  width: 32px;
  border-radius: 25px;
  transition: 0.2s;

  &::before {
    content: "";
    display: block;
    position: absolute;
    top: 2px;
    left: 2px;
    width: 1rem;
    height: 1rem;
    background-color: #fff;
    border-radius: 50%;
    transition: 0.2s;
    box-shadow: 0 4px 8px -4px rgba(0, 0, 0, 0.75);
  }

  &.is-active {
    background-color: $primary-color;

    &::before {
      left: 14px;
    }
  }
}
```

🦄 Javascript
---
```Javascript
const toggles = document.querySelectorAll(".toggle");
if (toggles) {
  toggles.forEach(toggle => {
    toggle.addEventListener("click", event => {
      const button = event.target;
      button.classList.toggle("is-active");
    });
  });
}
```