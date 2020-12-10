https://tensorflow.blog/%EC%9C%88%EB%8F%84%EC%9A%B0%EC%A6%88%EC%97%90-%EC%95%84%EB%82%98%EC%BD%98%EB%8B%A4-%ED%85%90%EC%84%9C%ED%94%8C%EB%A1%9C%EC%9A%B0-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0/


1. Anaconda 홈페이지에서 Anaconda Download 및 Install
  - 텐서플로우는 파이썬 3.7 버전을 지원하지 않으므로 파이썬 3.6을 사용하는 아나콘다 5.2버전 다운받아 설치
  - https://repo.anaconda.com/archive/Anaconda3-5.2.0-Windows-x86_64.exe
2. 콘다 및 파이썬 패키지 업데이트
  - Anaconda Prompt 실행
  - 사내 인증서 문제로 인증서 무시 옵션 실행
	 > conda config --set ssl_verify False
  - Conda 자체 업데이트
	 > conda update -n base conda
  - 파이썬 패키지를 모두 최신 버전으로 업데이트
	 > conda update --all
4. 텐서플로 설치
  - pip 인증서 무시 옵션 (--trusted-host pypi.org --trusted-host files.pythonhosted.org)
  - python pip update 
	 > python -m pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org --upgrade pip
  - 텐서플로우 설치 
	 > pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org tensorflow
6. 쥬피터 노트북 실행
  - 쥬피터 노트북 실행 path 설정 
	 : jupyter notebook --generate-config (파일이 생성안되었을 시)
	 :  jupyter_notebook_config.py열기 (사용자 폴더 내 .jupyer 폴더 내에 있음. ex: C:\Users\Administrator.DO-CHOONGHOON07\.jupyter)
	 :  c.NotebookApp.notebook_dir = 'd:\workspace\python' 로 변경
  - 쥬피터 노트북 기본 browser 변경
	  :  jupyter_notebook_config.py열기 (사용자 폴더 내 .jupyer 폴더 내에 있음. ex: C:\Users\Administrator.DO-CHOONGHOON07\.jupyter)
	  :  c.NotebookApp.browser = u'C:/Program Files (x86)/Google/Chrome/Application/chrome.exe %s' 로 변경
  - 쥬피터 노트북 실행. 
	 Anaconda Prompt 실행
	 > jupyter notebook
  
    
<참고>
Tensor Flow 2.0에서 1.0 코드 돌리기
아래 코드 입력

import tensorflow.compat.v1 as tf
tf.disable_v2_behavior()
