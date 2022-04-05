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

### ✨ Advanced
```html
<div class="toggle toggle-switch toggle-controller" data-toggle="alarm-services"></div>
<div class="toggle toggle-switch" data-toggle="alarm-services"></div>
<div class="toggle toggle-switch" data-toggle="alarm-services"></div>
<div class="toggle toggle-switch" data-toggle="alarm-services"></div>
<div class="toggle toggle-switch" data-toggle="alarm-services"></div>
```
- 토글이 여러 개인 경우, `dataset`을 활용하여 구분합니다.
- 한 개의 컨트롤러가 전체 토글을 통제하는 경우에 해당 `dataset`의 토글 전체를 활성화 하거나 해제합니다.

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
### ✨ Basic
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
- 토글을 클릭하면 해당 요소에 클래스명 `is-active`를 추가합니다.

### ✨ Advanced
```Javascript
const dataToggles = document.querySelectorAll("[data-toggle]");
const controllers = document.querySelectorAll(".toggle-controller");
controllers.forEach(controller => {
  controller.addEventListener("click", event => {
    const toggleName = event.target.dataset.toggle;
    const toggles = document.getElementsByName(toggleName);

    if (!controller.classList.contains("is-active")) {
      dataToggles.forEach(toggle => {
        event.target.dataset.toggle === toggle.dataset.toggle && (toggle.classList = controller.classList);
      });
    }
  });
  dataToggles.forEach(toggle => {
    if (!toggle.classList.contains(".controller")) {
      toggle.addEventListener("click", () => {
        toggle.classList.contains("is-active") && controller.classList.add("is-active");
      });
    }
  });
});
```
- `dataset`을 가진 토글과 그 중에 클래스명 `toggle-controller`가 들어있는 컨트롤러를 찾습니다.
- 컨트롤러 토글을 클릭하면 해당 요소의 `dataset`과 클래스명 `is-active`의 상태를 파악합니다.
- `dataset`이 동일한 나머지 요소들과 컨트롤러는 토글이 활성화 되어있는 경우에는 전체 비활성화, 비활성화 되어있는 경우에는 전체 활성화 합니다.