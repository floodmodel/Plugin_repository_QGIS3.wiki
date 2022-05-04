# 1. QGIS 설치
* QGIS 3.10을 사용 시에는 파일경로와 파일명은 모두 영문 또는 숫자를 사용해야 합니다. <br/>
* OS 운영체제 기준은 Windows10을 기준으로 합니다. <br/>
  (Windows 10, 64 bit OS에서 64bit [**QGIS 3.10.xx 버전**](https://qgis.org/downloads/) 설치를 권장함.)


# 2. QGIS 관련사이트
* QGIS 홈페이지 : [**[Link]**](https://qgis.org/ko/site/)
* QGIS 한글문서(지침서, 교육교재 등) :  [**[Link]**](https://qgis.org/ko/docs/index.html#)
* OSGeo(Open Source GeoSpatial) 한국어지부 : [**[Link]**](https://osgeo-kr.tistory.com/m/category/%EC%98%A4%ED%94%88%20%EC%86%8C%EC%8A%A4%20GIS/QGIS) 
* QGIS 기능별 활용 사례가 잘 정리되어 있는 블로그 :  [**[GGRS : Geoscience, GIS, & Remote Sensing]**](https://blog.daum.net/geoscience)
* QGIS 오프라인 교육 :  [**[LX 공간정보아카네미]**](https://lxsiedu.or.kr/)

# 3. Plugin 설치
GRM, G2D, Cell edit, Drainage 플러그인 모두 ZIP이나 저장소 방식으로 플러그인 설치가 가능합니다. <br/>

## 저장소 방식 설치
1. QGIS 상단 메뉴에서 [플러그인]-[플러그인 관리 및 설치]-[설정]으로 이동 후 추가 버튼을 누릅니다.
2. 이름을 작성 후 URL에 아래 경로를 입력합니다. <br/>
   https://raw.githubusercontent.com/floodmodel/Plugin_repository_QGIS3.10/main/plugins.xml

   ![](https://github.com/floodmodel/Plugin_repository_QGIS3.10/blob/main/image/QGIS_Plugin_connect.png)

3. [확인] 버튼을 누른 후 [모든 저장소 다시 불러오기] 버튼을 눌러 플러그인을 저장소를 Reload 합니다.
4. [설치됨]으로 이동 후 검색 창에 원하는 플러그인의 이름을 검색하고 플러그인을 선택하고 [플러그인 설치]를 눌어 설치는 진행하면 QGIS 상단 플러그인 툴바에 추가됩니다.  

## ZIP 방식 설치
1. 다음 링크에서 원하는 플러그인의 ZIP을 다운로드 받습니다.[**[Link]**](https://github.com/floodmodel/Plugin_repository_QGIS3.10) 
   (ZIP은 각 폴더 안에서 가장 최신 날짜의 파일을 다운로드 받으면 됩니다.)
2. QGIS 상단 메뉴에서 [플러그인]-[플러그인 관리 및 설치]-[ZIP 파일에서 설치]로 이동 후 "ZIP 파일" 경로에 다운로드 받은 플러그인 ZIP의 경로를 입력합니다.

   ![](https://github.com/floodmodel/Plugin_repository_QGIS3.10/blob/main/image/download_as_zip.PNG)

3. [플러그인 설치] 버튼을 눌러 플러그인 설치를 진행합니다. 

## 다운로드 
- QGIS plug-in : GRM   ---  [**[Link]**](https://github.com/floodmodel/Plugin_repository_QGIS3.10/tree/main/QGIS_GRM)에서 Zip 다운로드<br/>
- QGIS plug-in : G2D  ---  [**[Link]**](https://github.com/floodmodel/Plugin_repository_QGIS3.10/tree/main/QGIS_G2D) 에서 Zip 다운로드<br/>
- QGIS plug-in : Drainage  ---  [**[Link]**](https://github.com/floodmodel/Plugin_repository_QGIS3.10/tree/main/QGIS_Drainage) 에서 Zip 다운로드 <br/>
- QGIS plug-in : Cell editor  --- [**[Link]**](https://github.com/floodmodel/Plugin_repository_QGIS3.10/tree/main/QGIS_Celleditor) 에서 Zip 다운로드<br/>




