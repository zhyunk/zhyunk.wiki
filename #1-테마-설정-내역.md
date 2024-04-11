> 🍴forked from https://github.com/cotes2020/jekyll-theme-chirpy  

<br>

## 📍 테마 적용 참고 링크 
- https://ree31206.tistory.com/entry/github-pages-블로그-만들기-테마-적용하기Chirpy  

<br>

## 📍 이전 레포지토리에서 작업
### 1. _config.yml
프로필 이미지 & 게시글 이미지 주소 입력 형태 설정  
- 이미지 서버 도메인 이후 경로만 입력 -> 전체 url 입력

<br>

### 2. include/sidebar.html 
- 트위터 삭제
- email 아이콘 클릭 시 mailto: 코드 사용으로 인해 모바일 환경에서만 동작하던 것을   
 pc 환경에서도 이메일 아이콘을 누르면 새 창에서 "gmail에서 이메일 보내기"가 나타나도록 수정  
 (참고 : https://weblin.tistory.com/12)  

<br><br>

## 📍 현재 레포지토리에서 작업
### 1. 프로필 이미지 테두리 흰색 선 삭제
- _sass/addon/commons.scss  
https://github.com/zhyunk/zhyunk.github.io/blob/4a5fde239f24d721ee6d7beb3789c37f63bad7f0/_sass/addon/commons.scss#L735-L735
  ```css
    #avatar {
      ...
      /* box-shadow: var(--avatar-border-color) 0 0 0 2px; */
      ...
    }
  ```

<br>

### 2. 파비콘, 아바타 등록
- 파비콘 파일 위치 : /assets/img/favicons  
  `*.png`, `*.ico` 파일은 교체, `site.webmenifest` 파일은 열어서 값 확인
- 아바타 설정 : https://github.com/zhyunk/zhyunk.github.io/blob/4a5fde239f24d721ee6d7beb3789c37f63bad7f0/_config.yml#L80

<br>

### 3. 폰트 변경
- [1f91cb973e7aeafabba2c10a07a83313ea62442e](https://github.com/zhyunk/zhyunk.github.io/commit/1f91cb973e7aeafabba2c10a07a83313ea62442e)

<br>

### 4. 이메일 아이콘 클릭시 새창에서 실행되도록 수정
- _includes/sidebar.html  
https://github.com/zhyunk/zhyunk.github.io/blob/ab8011e7e43bc3f6eaf3d6d23d0441ed51c27094/_includes/sidebar.html#L69  
  ```liquid
       {% when 'email' %}
          {% assign email = site.social.email | split: '@' %}
          {%- capture url -%}
              javascript:window.open('mailto:' + ['{{ email[0] }}','{{ email[1] }}'].join('@'))
          {%- endcapture -%}
  ```
<br>

### 5. 깃허브 아이콘과 이메일 아이콘 사이에 티스토리 블로그 아이콘 & 링크 추가
- 티스토리 블로그 주소 등록 : _config.yml  
https://github.com/zhyunk/zhyunk.github.io/blob/d69360c57b92f6d45651310a539e89b430ed5581/_config.yml#L35  
  ```yml
  social:
    name: ..
    email:..
    links:
      - https://github.com/zhyunk 
      - https://blog.zhyun.kim # <-- tistory 추가
  ..
  ```
<br>

- 티스토리 아이콘 등록 : _data/contact.yml  
https://github.com/zhyunk/zhyunk.github.io/blob/d69360c57b92f6d45651310a539e89b430ed5581/_data/contact.yml#L6-L7
  ```yml
  - type: tistory
    icon: "fa-sharp fa-solid fa-t"
  ```
<br>

- 티스토리 아이콘 출력 : _includes/sidebar.html  
https://github.com/zhyunk/zhyunk.github.io/blob/d69360c57b92f6d45651310a539e89b430ed5581/_includes/sidebar.html#L62-L65
  ```liquid
          {% when 'tistory' %}
            {%- capture url -%}
              {{ site.social.links[1] }}
            {%- endcapture -%}
  ```

<br>

### 6. comments - giscus 설정
giscus.app을 통해 설정 정보를 얻어야 한다 (repo_id, category, category_id) 

https://giscus.app/ 사이트를 통해서 값을 입력하면서 쭉 따라가다가 마지막에 script가 나오면 테마에 적용할 차례가 된다.

(24.03.11 기준) crispy 테마를 사용하는 경우 _config.yml의 설정 값에 comments.active 필드가 없는데, 추가해주어야 댓글창이 노출된다.

그리고 lang 값을 한국어로 지정한 경우, ko가 아닌 값을 입력했다면 giscus를 적용함에 있어서 오류가 발생한다.
따라서 ko가 아닌 값(ex. ko-KR)을 입력한 경우 `comments.giscus.lang`값에 `ko`를 입력해주어야 한다.

https://github.com/zhyunk/zhyunk.github.io/commit/49c0b0cc2fc0d6d3df4038a39d1b94132115f215
```yml
comments:
  active: giscus
  provider: giscus 
  ...
  giscus:
    repo: zhyunk/zhyunk.github.io
    repo_id: asdasd
    category: General
    category_id: asdasd
    mapping: # optional, default to 'pathname'
    input_position: # optional, default to 'bottom'
    lang: ko 
    reactions_enabled: # optional, default to the value of `1`
```

<br>

### 7. 테마 모드 스위치 항상 기능하도록 설정

\_config.yml에서 `theme_mode` 에 값을 지정하면 사이드바 하단의 테마 모드 변경 스위치가 사라지기 때문에, 항상 스위치가 떠있고 기능하도록 수정   

- \_includes/head.html : `{% unless site.theme_mode %}`와 `{% endunless %}` 삭제  
  [https://github.com/zhyunk/zhyunk.github.io/blob/9ed09acdd7284212b420456cb4404dfbb4a9f1e9/_includes/head.html#L136](https://github.com/zhyunk/zhyunk.github.io/blob/9ed09acdd7284212b420456cb4404dfbb4a9f1e9/_includes/head.html#L136)  
  <br>
  
- \_includes/sidebar.html : `{% unless site.theme_mode %}`와 `{% endunless %}` 삭제  
  [https://github.com/zhyunk/zhyunk.github.io/blob/9ed09acdd7284212b420456cb4404dfbb4a9f1e9/_includes/sidebar.html#L46-L52](https://github.com/zhyunk/zhyunk.github.io/blob/9ed09acdd7284212b420456cb4404dfbb4a9f1e9/_includes/sidebar.html#L46-L52)   
  