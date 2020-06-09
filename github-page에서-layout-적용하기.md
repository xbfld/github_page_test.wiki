## 적용 방법
Markdown 파일 앞 부분(Front Matter 전문(前文))에 다음과 같이 추가한다.
```md
---
layout: <원하는 layout>
---
```

## layout의 위치
각 page의 layout은 _layouts/에 존재하는 양식에 대해서만 사용 가능하다.
예를 들어 github page에서 적용 가능한 테마로 cayman이 있다. 테마는 다음과 같이 설정해 적용할 수 있다.

_config.yml
```yml
theme: jekyll-theme-cayman
```

cayman 테마의 원본 저장소([pages-themes/cayman](https://github.com/pages-themes/cayman))를 확인해보면
[_layouts/default.html](https://github.com/pages-themes/cayman/blob/master/_layouts/default.html) 파일을 발견할 수 있다. 따라서 해당 layout을 적용해 page를 작성한다면 다음과 같이 전문을 설정하면 된다.

```md
---
layout: default
---
```

## 기본 layout 설정하기
site에 걸쳐 default.html를 기본 layout으로 설정하고 싶다면 다음과 같이 _config.yml를 작성하면 된다.

_config.yml
```yml
defaults:
  -
    scope:
      path: "" # an empty string here means all files in the project
    values:
      layout: "default"
```

명시적으로 layout을 설정하지 않을 경우에는 아무런 layout 없이 기본적인 Markdown 형태로 렌더링 된다. 따라서 _config.yml에서 default.html가 기본 layout으로 적용되도록 설정해주어야 한다.

page.html, home.html, post.html 등 다양한 layout을 제공하는 테마도 있다.

## 참고자료
https://jekyllrb.com/docs/layouts/
https://jekyllrb.com/docs/configuration/front-matter-defaults/