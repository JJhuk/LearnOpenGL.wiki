# LearnOpenGL - Creating a window

url: https://learnopengl.com/Getting-started/Creating-a-window
생성일: 2020년 12월 20일 오후 7:27

멋진 그래픽을 만들기 전에 먼저 해야할 일은 OpenGL 컨텍스트와 그릴 응용프로그램 창을 만드는 것입니다. 그러나 이러한 작업은 운영체제별로 다르며 OpenGL은 의도적으로 이러한 작업을 자체 추상화하려고 합니다. 즉, 창을 만들고 컨텍스트를 정의하고 사용자 입력을 모두 직접 처리해야 합니다.

다행이도 우리가 추구하는 기능을 제공하는 라이브러리가 꽤 많이 있습니다. 일부는 OpenGL 전용이기도 합니다. 이러한 라이브러라ㅣ는 우리에게 모든 운영 체제 별 작업을 저장하고 렌더링 할 창과 OpenGL 컨텍스트를 제공합니다. 더 많이 사용되는 라이브러리 중 일부는 GLUT, SDL, SFML 및 GLFW입니다. LearnOpenGL에서는 **GLFW** 를 사용 할 것입니다. 다른 라이브러리를 자유롭게 사용하세요. 대부분의 설정은 GLFW의 설정과 유사합니다.

## GLFW

GLFW는 특히 OpenGL을 대상으로 하는 C로 작성된 라이브러리입니다. GLFW는 화면에 오브젝트를 렌더링하는 데 필요한 필수품들을 제공합니다. 이를 통해 OpenGL 컨텍스트를 만들고, 창 매개 변수를 정의하고, 사용자 입력을 처리 할 수 있습니다.

이 장과 다음 장의 초점은 GLFW를 시작하고 실행하는 것입니다. GLFW가 OpenGL 컨텍스트를 적절하게 생성하는지, 그리고 간단한 창을 표시하는지 확인하는 것입니다. 이 장에서는 GLFW 라이브러리를 검색, 구축 및 연결하는 단계별 접근 방식을 취합니다. 이 문서에서는 MIcrosoft Visual Studio 2019 IDE를 사용합니다 (더 최신 Visual Studio 버전에서는 프로세스가 동일함) Visual Studio(또는 이전 버전)를 사용하지 않는 경우 걱정하지 마십시오. 이 프로세스는 다른 대부분의 IDE에서도 유사합니다.

## Building GLFW

GLFW는 해당 웹 페이지에서 [다운로드](http://www.glfw.org/download.html) 할 수 있습니다. GLFW는 이미 비주얼 스튜디오 2012부터 2019까지 사전 컴파일된 바이너리와 헤더 파일을 가지고 있지만, 완전성을 위해 소스 코드에서 GFLW를 직접 컴파일 할 것입니다. 이것은 모든 라이브러리가 미리 컴파일된 바이너리 파일을 사용할 수 있는 것은 아니기 때문에 스스로 오픈 소스 라이브러리를 컴파일한 과정에 대해 배울 수 있습니다. 그럼 *Source package* 를 다운로드 하겠습니다.

모든 라이브러리를 64bit 바이너리 파일로 구축하므로 미리 컴파일된 바이너리 파일을 사용하는 경우 64비트 바이너리 파일을 가져와야 합니다.

원본 패키지를 다운로드 했으면 압축을 풀고 열어주세요. 몇 가지 항목만 볼 것입니다.

- 컴파일 결과 라이브러리
- **include** 폴더

소스 코드에서 라이브러리를 컴파일하면 결과 라이브러리가 CPU/OS에 완벽히 알맞게 조정됩니다. 이렇게 항상 미리 컴파일된 바이너리들이 항상 제공되는 것은 아닙니다.(때로는 사전 컴파일된 바이너리를 시스템에 사용할 수 없습니다.) 그러나 오픈월드에서 소스 코드를 제공하는 데 있어서 문제는 모든 사람들이 자신의 애플리케이션을 개발하기 위해 동일한 IDE 또는 빌드 시스템을 사용하는 것은 아니며, 이는 제공된 프로젝트/솔루션 파일이 다른 사람의 설정과 호환되지 않을 수 있다는 것을 의미합니다. 따라서 사람들은 주어진 .c/.cpp 및 .h/.hpp 파일을 사용하여 자신만의 프로젝트/솔루션을 설정해야 합니다. 이는 번거로운 일이며, 이러한 이유로 CMake라는 도구가 있습니다.

### CMake

CMake는 미리 정의된 CMake 스크립트를 사용하여 소스 코드 파일 모음에서 사용자가 선택한 프로젝트/솔루션 파일을 생성할 수 있는 도구입니다.(예: Visual Studio, Code::Blocks, Eclipse) 이를 통해 라이브러리를 컴파일하는 데 사용할 수 있는 GLFW의 소스 패키지에서 Visual Studio 2019 프로젝트 파일을 생성할 수 있습니다. 먼저 CMake를 다운로드 해서 설치해야 합니다. CMake는 [다운로드 페이지](https://cmake.org/download/)에서 다운로드 할 수 있습니다.

CMake가 설치되면 명령줄 또는 GUI를 통해 CMake를 실행하도록 선택할 수 있습니다. 너무 복잡하지 않기 때문에 GUI를 사용합니다. CMake에는 바이너리 파일을 저장할 소스 코드 폴더와 대상 폴더가 필요합니다. 소스 코드 폴더의 경우 다운로드한 GFLW 원본 패키지의 루트 폴더를 선택하고 빌드 폴더의 경우 새 디렉토리 *build* 를 생성한 다음 해당 디렉토리를 선택합니다.

![cmake](https://user-images.githubusercontent.com/31194565/104086622-db25de80-529c-11eb-9f70-f7621458c5e0.png)

소스와 대상 폴더가 설정되면 CMake가 필요한 설정과 소스 코드를 읽을 수 있도록 `Configure` 버튼을 클릭해주세요. 그런 다음 프로젝트의 생성기를 선택해야 하며 Visual Studio 2019를 사용하고 있으므로 `Visual Studio 16` 옵션을 선택합니다. (Visual Studio 2019는 Visual studio 16이라고도 함.) 그러면 CMake는 결과 라이브러리를 구성하기 위해 가능한 빌드 옵션을 표시합니다. 기본값을 그대로 두고 `Configure` 를 다시 클릭하여 설정을 저장할 수 있습니다. 설정이 완료되면 `Generate`를 클릭하면 결과 프로젝트 파일이 `build` 폴더에 생성됩니다.

### 편집

이제 `build` 폴더에서 `GLFW.sln` 파일을 찾을 수 있으며 Visual Studio 2019로 이 파일을 엽니다. CMake가 이미 적절한 구성 설정이 포함된 프로젝트 파일을 생성 했으므로 솔루션을 빌드하기만 하면 됩니다. CMake는 64비트 라이브러리로 컴파일되도록 솔루션을 자동으로 구성해야 합니다. 이제 빌드 솔루션을 누르십시오. 그러면 `glfw3.lib` 라는 `build/src/debug` 에서 찾을 수 있는 컴파일 된 라이브러리 파일이 제공됩니다. 

라이브러리를 생성 한 후에는 IDE가 라이브러리와 OpenGL 프로그램의 포함 파일을 찾을 위치를 알고 있는지 확인해야 합니다. 이 작업에는 두가지 일반적인 접근 방식이 있습니다.

1. IDE/컴파일러의 `/lib` 및 `/include` 폴더를 찾고 GLFW의 `include` 폴더의 내용을 IDE의 `/include` 폴더에 추가하고 마찬가지로 `glfw3.lib` 를 IDE의 `/lib` 폴더. 이것은 작동하지만 권장되는 접근 방식은 아닙니다. 라이브러리를 추적하고 파일을 포함하기가 어렵고 IDE/컴파일러를 새로 설치하면 이 프로세스를 모두 다시 수행해야 합니다.
2. 또 다른 접근 방식(권장)은 IDE/컴파일러에서 참조 할 수 있는 타사 라이브러리의 모든 헤더 파일/라이브러리를 포함하는 선택한 위치에 새 디렉터리 집합을 만드는 것입니다. 예를 들어, OpenGL 프로젝트에 대한 모든 라이브러리 및 헤더 파일을 각각 저장하는 `Lib` 및 `include` 폴더를 포함하는 단일 폴더를 만들 수 있습니다. 이제 모든 타사 라이브러리가 단일 위치 (여러 컴퓨터에서 공유 될 수 있음) 내에 구성됩니다. 그러나 요구 사항은 새 프로젝트를 만들 때마다 해당 디렉터리를 찾을 위치를 IDE에 알려야 한다는 것입니다.

원하는 위치에 필요한 파일이 저장되면 첫 번째 OpenGL GLFW 프로젝트를 생성을 시작할 수 있습니다.

## 우리의 첫 프로젝트

먼저 Visual Studio를 열고 새 프로젝트를 만듭니다. 여러 옵션이 주어지면 C++를 선택하고 `빈 프로젝트` 를 선택하세요.(프로젝트에 적절한 이름을 지정하는 것을 잊지 마십시오). 64 비트에서 모든 작업을 수행하고 프로젝트 기본 값은 32비트이므로 디버그 옆 상단에 있는 드롭 다운을 x86을 x64로 변경해야 합니다.

이 작업이 완료되면 이제 첫 번째 OpenGL 응용 프로그램을 만들 수 있는 작업 공간이 생겼습니다.

## 링킹

프로젝트에서 GLFW를 사용하려면 라이브러리를 프로젝트와 연결해야 합니다. 링커 설정에서 `glfw3.lib` 를 사용하도록 지정하면 됩니다. 그러나 우리 프로젝트는 타사 라이브러리를 다른 디렉토리에 저장하기 때문에 `glfw3.lib` 를 찾을 위치를 아직 알지 못합니다. 따라서 먼저 이 디렉토리를 프로젝트에 추가해야 합니다.

IDE가 라이브러리를 찾고 파일을 포함해야 할 때 이 디렉토리를 고려하도록 지시 할 수 있습니다. 솔루션 탐색기에서 프로젝트 이름을 마우스 오른쪽 단추로 클릭 한 다음 아래 이미지와 같이 `VC++ 디렉터리` 로 이동합니다.

![vc_directories](https://user-images.githubusercontent.com/31194565/104086626-dc570b80-529c-11eb-9782-04a35a0c2bd2.png)

거기에서 프로젝트에 검색 할 위치를 알리기 위해 자신의 디렉토리를 추가 할 수 있습니다. 이 작업은 텍스트에 수동으로 삽입하거나 적절한 위치 문자열을 클릭하고 `<Edit...>` 옵션을 선택하여 수행 할 수 있습니다. `라이브러리 디렉토리` 및 `포함 디렉토리` 모두에 대해 다음을 수행하십시오

![include_directories](https://user-images.githubusercontent.com/31194565/104086624-dbbe7500-529c-11eb-9662-fcfbf84ab38d.png)

여기에서 원하는 만큼의 추가 디렉토리를 추가 할 수 있으며 IDE의 그 지점에서 라이브러리 및 헤더 파일을 검색 할 때 해당 디렉토리도 검색합니다. GLFW의 `include` 폴더가 포함되면 `<GLFW/..>` 를 포함하여 GLFW의 모든 헤더 파일을 찾을 수 있습니다. 라이브러리 디렉토리에도 동일하게 적용됩니다. 

이제 VS가 필요한 모든 파일을 찾을 수 있으므로 마침내 `Linker` 탭과 `Input` 으로 이동하여 GLFW를 프로젝트에 연결할 수 있습니다.

![linker_input](https://user-images.githubusercontent.com/31194565/104086625-dbbe7500-529c-11eb-8a08-0a8ef15471ac.png)


그런 다음 라이브러리에 연결하려면 링커에 라이브러리 이름을 지정해야 합니다. 라이브러리 이름이 glfw3.lib 이므로 추가 종속성 필드에 추가 하고 (수동으로 또는 `<Edit..>` 옵션을 사용하여) 그 시점부터 컴파일 할 때 GLFW의 링크가 연결됩니다. GLFW외에도 OpenGL 라이브러레 링크 항복을 추가해야하지만 이는 운영 체제에 따라 다를 수 있습니다.

### OpenGL library on Windows

Windows를 사용하는 경우 OpenGL 라이브러리 `opengl32.lib` 는 Visual Studio를 설치할 때 기본적으로 설치되는 Micorosoft SDK와 함께 제공됩니다. 이 장은 VS 컴파일러를 사용하고 Windows에 있으므로 링커 설정에 `opengl32.lib`를 추가합니다. OpenGL 라이브러리에 해당하는 64비트 라이브러리는 32비트에 해당하는 것과 마찬가지로 `opengl32.lib`라고 합니다. 약간 불행한 이름입니다.

### OpenGL library on Linux

Linux 시스템에는 링커 설정에 `-lGL` 을 추가하여 `[libGL.so](http://libgl.so)` 라이브러리에 링크해야 합니다. 라이브러리를 찾을 수 없다면 Mesa, Nvidia 또는 AMD dev 패키지를 설치해야 할 것입니다.

그런 다음 링커 설정에 GLFW 및 OpenGL 라이브러리를 모두 추가하면 다음과 같이 GLFW 용 헤더 파일을 포함 할 수 있습니다.

```

#include <GLFW\glfw3.h>

```

GCC로 컴파일하는 Linux 사용자의 경우 다음 명령 줄 옵션이 프로젝트 컴파일에 도움이 될 수 있습니다. `-lglfw3 -lGL -lx11 -lpthread -lXrandr -lXi -ldl`. 해당 라이브러리를 올바르게 연결하지 않으면 *undefined reference* 오류가 많이 발생합니다.

이것으로 GLFW의 설정 및 구성을 마칩니다.

## GLAD

아직 해야할 일이 하나 더 남아 있습니다. OpenGL은 실제로 표준/사양일 뿐이므로 특정 그래픽카드가 지원하는 드라이버에 대한 사양을 구현하는 것은 드라이버 제조업체에 달려 있습니다. OpenGL 드라이버에는 여러 버전이 있으므로 대부분의 기능의 위치는 컴파일 시 알 수 없으므로 런타임에 알아야 합니다. 그런 다음 필요한 기능의 위치를 검색하여 나중에 사용할 수 있도록 함수 포인터에 저장하는 것이 개발자의 작업입니다. 이러한 위치 검색은 OS별로 다릅니다. Windows에서는 다음과 같습니다.

```

// 함수 프로토타입 정의
typedef void (*GL_GENBUFFERS) (GLsizei, GLuint*);
// 함수를 찾고 함수 포인터에 할당합니다
GL_GENBUFFERS glGenBuffers  = (GL_GENBUFFERS)wglGetProcAddress("glGenBuffers");
// 평상지와 같이 함수를 호출할 수 있습니다.
unsigned int buffer;
glGenBuffers(1, &buffer);

```

코드가 복잡 해 보이고 아직 선언되지 않은 각 기능에 대해 이 작업을 수행하는 것은 번거로운 프로세스입니다. 감사하게도, 이러한 목적을 위한 라이브러리도 있으며, GLAD 가 인기 있고 최신 라이브러리입니다.

### Setting up GLAD

GLAD는 [오픈소스](https://github.com/Dav1dde/glad) 라이브러리로, 우리가 이야기한 모든 번거로운 작업을 관리합니다. GLAD의 구성 설정은 대부분의 일반적인 오픈 소스 라이브러리와 약간 다릅니다. GLAD는 [웹 서비스](http://glad.dav1d.de)를 사용하여 어떤 버전의 OpenGL에 대해 정의할지 알려주고 해당 버전에 따라 모든 OpenGL 관련 기능을 로드할 수 있습니다.

GLAD [웹서비스](http://glad.dav1d.de)에서 언어가 C++로 설정되어 있는지 확인하고 API섹션에서 3.3이상의 OpenGL 버전을 선택합니다.( 사사용할 버전이며, 높은 버전도 괜찮습니다.) 또한 프로필이 *Core* 로 설정되어있고 *Generate a loader* 옵션이 선택되어 있는지 확인하십시오. 확장명(일단)을 무시하고 *Generate* 를 클릭하여 결과 라이브러리 파일을 생성합니다.

지금쯤이면 GLAD는 2개의 include 폴더와 하나의 `glad.c` 파일이 들어 있는 zip 파일을 제공할껍니다. include 폴더(`glad` 와 `KHR`) 를 모두 include (또한 이 폴더를 가리키는 항목 추가)에 복사하고 `glad.c` 파일을 프로젝트에 추가합니다.

이전 단계를 거친 후 파일 위에 다음 include 지시문을 추가 할 수 있습니다.

```cpp
#include <glad/glad.h> 
```

컴파일 버튼을 눌러도 오류가 발생하지 않아야 합니다. 이 시점에서 GLFW 및 GLAD를 실제로 사용하여 OpenGL 컨텍스트를 구성하고 창을 생성하는 방법에 대해 논의는 다음장으로 미루겠습니다. 모든 인클루드 및 라이브러리 디렉토리가 올바르고 링커 설정의 라이브러리 이름이 해당 라이브 러리와 일치하는지 확인하십시오.

## Additional resources

- [GLFW: Window Guide](http://www.glfw.org/docs/latest/window_guide.html): GLFW 창 설정 및 구성에 대한 공식 GLFW 가이드.
- [Building applications](http://www.opengl-tutorial.org/miscellaneous/building-your-own-c-application/): 애플리케이션의 컴파일 / 링크 프로세스에 대한 유용한 정보와 발생할 수 있는 오류(해결책포함)의 광범위한 목록을 제공합니다.
- [GLFW with Code::Blocks](http://wiki.codeblocks.org/index.php?title=Using_GLFW_with_Code::Blocks): Blocks IDE에서 GLFW를 빌드합니다.
- [Running CMake](http://www.cmake.org/runningcmake/): Windows와 Linux에서 CMake를 실행하는 방법에 대한 간략한 개요입니다.
- [Writing a build system under Linux](https://learnopengl.com/demo/autotools_tutorial.txt): Linux에서 빌드 시스템을 작성하는 방법에 대한 Wouter Verholst의 autotools 튜토리얼
- [Polytonic/Glitter](https://github.com/Polytonic/Glitter): 모든 관련 라이브러리와 함께 미리 구성된 간단한 상용구 프로젝트. 모든 라이브러리를 직접 컴파일해야 하는 번거로움 없이 샘플 프로젝트를 원할 경우 유용합니다.