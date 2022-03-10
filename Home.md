[Guides](https://github.com/coralcat/coralcat.github.io/wiki/Guides)
* [Modal](https://github.com/coralcat/coralcat.github.io/wiki/Guides#modal)

## CSS
###  서식
* 들여쓰기는 2칸을 기본으로 합니다.
* 클래스명이 두 단어 혹은 두 어절 이상의 경우에는 `-`를 사용합니다.
* 스타일 작업을 위해서 id는 사용하지 않습니다.
* `{`규칙 선언에서 여는 중괄호 앞에는 공백을 넣습니다.
* `:`속성에서 문자 앞에는 공백을 넣지 말고, 뒤에 공백을 넣습니다.
* `}`새 줄에 규칙 선언의 닫는 중괄호를 넣습니다.

**Bad**
```
.avatar{
    border-radius:50%;
    border:2px solid white; }
.no, .nope, .not_good {
    // ...
}
#lol-no {
  // ...
}
```
**Good**
```
.avatar {
  border-radius: 50%;
  border: 2px solid white;
}

.one,
.selector,
.per-line {
  // ...
}
```