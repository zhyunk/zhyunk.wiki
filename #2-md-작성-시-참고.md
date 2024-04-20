## 코드 블럭에 liquid 코드 작성 할 경우
코드 전체를 `{% raw %}`와 `{% endraw %}`로 감싸줘야 한다.

<br>

#### md 작성 예시
\```liquid  
{% raw %}{% when 'tistory' %}  
&nbsp;&nbsp;&nbsp;&nbsp;{%- capture url -%}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{{ site.social.links[1] }}  
&nbsp;&nbsp;&nbsp;&nbsp;{%- endcapture -%}{% endraw %}  
\```  


#### 출력 예시
![image](https://github.com/zhyunk/zhyunk.github.io/assets/31812307/85f8c8bf-2a42-4419-8014-a27a474c66ae)

<br>

## keyboard 태그 사용: \<kbd>\</kbd> 

어떤 경우에는 <kbd>\<kbd>keyboard\</kbd></kbd> 태그를 사용하면 `백쿼트`를 사용하는것 보다 가독성이 좋아질 수 있다 