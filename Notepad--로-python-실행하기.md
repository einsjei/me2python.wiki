# Notepad++로 python 실행하기

Notepad++에서 python 실행 환경을 구성하기 위한 방법을 정리한다.

우선 최신 버전의 Notepad++를 설치한 후 플러그인 사용을 위해 PluginManager를 설치한다.

## Notepad++ PluginManager 설치 방법
link : [Releases · bruderstein/nppPluginManager · GitHub](https://github.com/bruderstein/nppPluginManager/releases)
* zip 파일을 다운 받아 압축을 푼 뒤 plugins 폴더(PluginManager.dll)와 updater 폴더(gpup.exe)의 파일을 Notepad++ 설치 폴더의 plugins 폴더와 updater 폴더에 복사해 넣는다.

## NppExec Plugin 설치 방법
1. Plugins > 'Plugin Manager' > 'Show Plugin Manager' 메뉴 선택
2. 새로운 창에서 'NppExec' plugin을 찾아 선택
3. 'Install' 버튼을 클릭하여 plugin 설치 후 Notepad++ 재시작
4. Plugin > 'NppExec' > 'Execute...' 메뉴 선택
5. 새로운 창에 python 실행파일(pythonw.exe) 경로와 실행 옵션 지정 *C:\Python36\pythonw.exe "$(FULL_CURRENT_PATH)"*
>- 일반적인 python 설치 한 경우의 python 실행 경로: *C:\python3.7\pythonw.exe*
>- Anaconda 설치를 통해 구성한 경우 python 실행 경로: *C:\Users\사용자\Anaconda3\pythonw.exe*
6. 'Save...' 버튼을 클릭하여 실행이름을 설정하고 실행명령을 저장
7. 'OK' 버튼을 클릭하면 Console 창에 실행되어 결과가 나타난다.

## 단축키 설정 방법
NppExec를 좀 더 편하게 사용하기 위해 단축키를 등록한다.
1. Plugins > 'NppExec' > 'Advanced Options' 메뉴 선택
2. 새로운 창에서 'Associated script' 항목에 위의 실행이름을 선택하고, item name을 작성한 후 'Add/Modify' 버튼을 클릭한다. Menu items에 뜨는지 확인!
3. 'Menu items'에 'Place to the Macros submenu'를 체크한다.
4. Macro > 'Modify shortcut/Delete Macro' 메뉴 선택
5. 새로운 창에서 'Plugin Commands' 탭을 선택하고, 'Menu items'에서 정한 item name을 찾는다. Modify 클릭!
6. 단축키를 선택한다. (Ctrl+Shift+C)