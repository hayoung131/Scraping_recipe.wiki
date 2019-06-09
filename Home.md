
# 시작하기
## 관련 url 참조
1. 가장 괜찮은 url
* [가상환경구축부터 django 자세히 설명되어있음](https://tutorial.djangogirls.org/ko/django_models/)
  *  이건 근데 sqlite 써서 mysql 연동부분을 따로 찾아봤음.
* [[영상]django 구조,어떻게 작동하는지](https://www.youtube.com/watch?v=LYmZB5IIwAI&feature=youtu.be)
* [(영상) django 실습](https://www.youtube.com/watch?v=Fn2XMeRmwe4&feature=youtu.be)
  * 이건 근데 django 2.0 이하의 버전을 사용하기때문에 urls 작성방법이 다름(url->path 로 바꾸고 서칭해봐야함)
2. MySQL 연동
* [https://itinerant.tistory.com/15](https://itinerant.tistory.com/15)
* [https://nachwon.github.io/database-mysql/](https://nachwon.github.io/database-mysql/)
  * 우리는 git 에도 올려야하고 하니까,, setting.py 에다가 DB연결 정보줄 때 비번이랑 다 쳐버리면안됨..그래서 따로 .cnf 파일에 정보 주고 세번째 주소처럼 해야되는데,, 에러계속 발생함.
  * / 가 아니라 \로 해주기 
![](![asbdf](https://user-images.githubusercontent.com/48742414/59147852-c7205800-8a3b-11e9-8974-7a239e4d4384.PNG))


>  DATABASES = {  
    'default': {  
        'ENGINE': 'django.db.backends.mysql',  
        'NAME': 'recipedata',  
        'USER': 'root',  
        'PASSWORD': '111111',  
        'HOST': 'localhost',  
        'PORT': '3306',  
        'OPTIONS': {  
            'init_command': 'SET sql_mode="STRICT_TRANS_TABLES"'  
        }}}  

  * 또는 이렇게 파일로도 지정해줄 수 있음
> DATABASES = {  
    'default': {  
        'ENGINE': 'django.db.backends.mysql',  
        'OPTIONS': {  
            'read_default_file': 'D:\djangogirls\mysql.cnf',  
        }  
    }  
}  

  * 파일은 이렇게
> [client]  
database=recipedata  
host=localhost  
port=3306  
user=root  
password=111111  
default-character-set=utf8  

  
3. 파이참 django mysql 연동
* [https://duzi077.tistory.com/126](https://duzi077.tistory.com/126)
* [https://blueshw.github.io/2016/02/02/django-setting-for-pycharm-community/](https://blueshw.github.io/2016/02/02/django-setting-for-pycharm-community/)

4. UI 
* [https://getbootstrap.com/docs/4.3/components/buttons/](https://getbootstrap.com/docs/4.3/components/buttons/)

5. Django 가 2.0으로 넘어가면서 바뀐 점
*  [https://kimdoky.github.io/django/2018/01/06/django_2_difference.html](https://kimdoky.github.io/django/2018/01/06/django_2_difference.html)
