Hi there, new to GitHub so I'm not sure exactly how best to communicate my issues... but that said, I'm attempting to initialize the Notion API setup using VisualCode on MacOS and am getting stuck with the importing of modules.

`ANON: /Users/ANON/Desktop/freewillyMBA/Coding/notion/notion-api-course [git:main] 
🌚 >>pip3 install -r requirements.txt
Collecting requests
  Downloading requests-2.26.0-py2.py3-none-any.whl (62 kB)
     |████████████████████████████████| 62 kB 2.0 MB/s 
Collecting python-dotenv
  Downloading python_dotenv-0.19.0-py2.py3-none-any.whl (17 kB)
Collecting certifi>=2017.4.17
  Downloading certifi-2021.5.30-py2.py3-none-any.whl (145 kB)
     |████████████████████████████████| 145 kB 84 kB/s 
Collecting charset-normalizer~=2.0.0; python_version >= "3"
  Downloading charset_normalizer-2.0.6-py3-none-any.whl (37 kB)
Collecting urllib3<1.27,>=1.21.1
  Downloading urllib3-1.26.7-py2.py3-none-any.whl (138 kB)
     |████████████████████████████████| 138 kB 33.5 MB/s 
Collecting idna<4,>=2.5; python_version >= "3"
  Downloading idna-3.2-py3-none-any.whl (59 kB)
     |████████████████████████████████| 59 kB 21.9 MB/s 
Installing collected packages: certifi, charset-normalizer, urllib3, idna, requests, python-dotenv
Successfully installed certifi-2021.5.30 charset-normalizer-2.0.6 idna-3.2 python-dotenv-0.19.0 requests-2.26.0 urllib3-1.26.7`

When I attempt to run the test_setup.py program I'm met with the following import error:

` freewilly: /Users/williamblack/Desktop/freewillyMBA/Coding/notion/notion-api-course [git:main] 
🌚 >>python test_setup.py
Traceback (most recent call last):
  File "test_setup.py", line 1, in <module>
    import requests
ImportError: No module named requests`

Any ideas on how best to address this?