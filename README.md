# developer-tools
개발자들이 사용하는 유용한 툴 소개, 개발자들이 사용하는 툴이기 때문에 개발과 관계없는 툴도 괜찮습니다. 

| 제작자 | OS | 이름 | 핵심 기능 | 설명 | 링크 |
|----|--------|------|-----------|---------|----|
| [MS](https://www.microsoft.com) | 🐧🖼 | [Visual Studio Code](#visual-studio-code) | 코드 에디터 | 오픈소스 기반, 자동완성, 디버깅, 플러그인(익스텐션) 지원 | [홈페이지](https://code.visualstudio.com/)|
| [Apple](https://www.apple.com) |  | Digital Color Meter | Color Picking | 화면상의 컬러 추출 | 기본 설치되어 있음 |
| [MS](https://www.microsoft.com) | 🖼 | Color Cop | Color Picking | 화면상의 컬러 추출 | [Download](http://colorcop.net/download/) |
| [JetBrains](https://www.jetbrains.com) | 🐧🖼 | [IntelliJ IDEA](#Intellij-IDEA) | IDE | Code Completion, 리팩토링, 테스트/디버깅, 플러그인 지원 | [홈페이지](https://www.jetbrains.com/idea/) |
| [Eclipse Foundation](https://www.eclipse.org)|🐧🖼|[Eclipse](https://www.eclipse.org/)| 코드에디터 | 오픈소스 기반, 자동완성, 디버깅, 플러그인 지원|[홈페이지](https://www.eclipse.org)|


## Visual Studio Code

MS에서 만든 오픈 소스 기반의 무료 에디터. 모든 OS에서 동작 가능하다. 
많은 익스텐션(플러그인)들을 유저들이 만들어 오픈소스로 제공하고 있으며 [일렉트론](https://electronjs.org/)을 기반으로 구동된다. 

## Color Picker

프론트엔드 개발을 하다보면 필수로 사용하게 되는 Color Picker.

Mac: Digital Color Meter(기본 설치)
Window: [Color Cop](http://colorcop.net/download/)

## IntelliJ IDEA

JetBrain에서 만든 Java기반의 에디터. 무료버전인 커뮤니티 버전과 유료버전인 얼티밋이 있으며, [Java/Swing](https://www.oracle.com/technetwork/java/architecture-142923.html)으로 개발되었습니다.
유료버전은 Perpetual Fallback License가 제공되어, 구매당시 버전을 영구적으로 쓸수 있는 라이센스입니다.

## Eclipse

Eclipse Foundation에서 개발한 오픈 소스 기반의 통합개발환경



장점
+ Windows, macOS, 리눅스 등에서 자유롭게 사용할 수 있습니다.
+ 자바 개발용으로 쓰이는 경우가 많지만 플러그인을 통해 여러 언어의 개발을 지원하고 있습니다.(C/C++, Python등)
+ 다양한 플러그인을 지원하기 때문에 개발에 많은 도움이 됩니다.


## Anaconda 아나콘다 

+ 아나콘다(Anaconda, Miniconda 포함)는 파이썬 기반 데이터 분석에 필요한 오픈소스를 모아놓은 개발 플랫폼이다. 아나콘다는 가상환경과 패키지를 관리할 수 있어 각 프로젝트 개발환경을 효율적으로 구성할 수 있다. [( 출처: velog.io )](https://velog.io/@decody/Python-Anaconda-%EA%B8%B0%EB%B3%B8%EC%84%A4%EB%AA%85#:~:targetText=%EC%95%84%EB%82%98%EC%BD%98%EB%8B%A4(Anaconda%2C%20Miniconda%20%ED%8F%AC%ED%95%A8),%EB%AA%A8%EC%95%84%EB%86%93%EC%9D%80%20%EA%B0%9C%EB%B0%9C%20%ED%94%8C%EB%9E%AB%ED%8F%BC%EC%9D%B4%EB%8B%A4.) 

+ 아나콘다에서 손쉽게 파이썬 등 가상환경을 만들고 여러 패키지를 설치할 수 있는 인터페이스가 구현되어 있습니다

+ 터미널에서도 라이브러리를 설치할 수 있지만 클릭 하나로 여러 라이브러리를 손쉽게 설치할 수 있습니다 

+ 딥러닝, 데이터 분석 등 버전이 계속해서 업데이트되어 충돌이 일어나는 tensorflow, pytorch와 같은 라이브러리 설치로 인해 번거롭게 삭제와 설치를 반복하지 않고 가상환경만 새롭게 생성해주면 되므로 편리합니다

![가상환경](./anacondaVirtualEnv.png)


### Source

[아나콘다 공식 홈페이지 https://www.anaconda.com/](https://www.anaconda.com/)