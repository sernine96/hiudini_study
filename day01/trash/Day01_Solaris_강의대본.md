# 마야 아티스트를 위한 Solaris 1일차

**진행자 대본 · 45분**

교재는 [Houdini_Solaris_Day01.pdf](./Houdini_Solaris_Day01.pdf), 실습은 [backup/Day01_Interface_bak11.hip](./backup/Day01_Interface_bak11.hip)을 사용합니다.

## 강의 전 화면 준비

PDF와 Houdini를 나란히 연다. 1일차 시연 저장본 backup/Day01_Interface_bak11.hip과 기본 연결 저장본 backup/Day01_Interface_bak1.hip을 각각 다른 Houdini 창에 열어 둔다. 3–7쪽은 1일차 시연 저장본, 8쪽 전반은 기본 연결 저장본, 8쪽 후반부터는 다시 1일차 시연 저장본을 사용한다.

## 진행 순서

- [1–3쪽 · 오늘의 실습 목표와 완성 화면](#day01-01) · 00–04분
- [4–5쪽 · Context와 작업 위치](#day01-04) · 04–13분
- [6–7쪽 · Solaris 화면과 노드 조작](#day01-05) · 13–21분
- [8–9쪽 · Mesh·UV 실습과 USD Prim 확인](#day01-07) · 21–41분
- [마무리 확인](#day01-09) · 41–45분
- PDF 10–11쪽 · 뷰포트 단축키 참고

<a id="day01-01"></a>

## PDF 1쪽 · Houdini to Solaris

*00–01분 | 인사*

> “안녕하세요. Houdini to Solaris 첫 시간입니다.”

<a id="day01-02"></a>

## PDF 2쪽 · 8회차 로드맵

*01–02분 | 로드맵에서 오늘 위치 확인*

**멘트**

> “오늘은 여덟 번의 스터디 중 첫 시간인 Interface입니다.”
>
> “마야에서 익숙한 화면 배치를 떠올려 볼게요. 왼쪽 Outliner에서 오브젝트를 고르고, 가운데 Viewport에서 모양을 보고, 오른쪽 Attribute Editor에서 값을 바꾸죠.”
>
> “후디니에서는 Network Editor에서 노드를 연결해 작업 순서를 만들어요. 노드를 선택하면 Parameters에서 값을 바꿀 수 있고, Scene View에서 결과를 확인할 수 있습니다. 오늘은 구와 박스를 가지고 이 세 창을 오가 볼게요.”
>
> “다음 시간에는 마야에서 만든 모델을 가져옵니다.”

<a id="day01-03"></a>

## PDF 3쪽 · 오늘의 실습 순서

*02–04분 | 실습 순서 소개*

**화면**

슬라이드에서 Interface → Context → Mesh 실습을 차례로 짚은 뒤 1일차 시연 저장본을 연다. Solaris Desktop의 Network Editor 경로 칸에 /stage를 입력한 뒤 `/stage/day01_sopimport`의 결과를 보여 준다.

**멘트**

> “먼저 Houdini 화면에서 노드를 만들고 결과를 보는 창을 찾아볼게요. 이어서 형상을 다루는 곳과 USD 씬을 구성하는 곳을 오가 보겠습니다. 마지막으로 구와 박스를 놓고, 박스를 옮긴 결과를 Solaris에서 확인해 볼게요.”
>
> “준비된 1일차 시연 저장본을 같이 열어 주세요. 지금 보이는 구와 박스가 오늘 실습에서 다룰 결과입니다. 네트워크 위쪽 경로에 `/stage`가 보이는지 확인해 주세요. 그럼 이 박스를 만든 노드는 어디에 있는지, `/obj`로 이동해서 찾아보겠습니다.”

<a id="day01-04"></a>

## PDF 4쪽 · 경로와 Context

*04–10분 | 같은 박스를 어디에서 다루나*

**화면**

Network Editor에서 `/obj` → day01_mesh 내부 → `/stage` 순으로 이동한다. PDF의 `/obj/geo1`은 일반 예시이며 시연용 네트워크는 `/obj/day01_mesh`다.

**멘트**

> “상단의 주소를 보세요. `/obj`에는 day01_mesh라는 Geometry 오브젝트가 있습니다. 더블클릭하면 주소 뒤에 day01_mesh가 붙고, 안에 box1과 sphere1이 보입니다. 마야에서 오브젝트 전체를 배치할 때와 모델의 생성 이력을 열어서 형상을 바꿀 때를 떠올려 보세요. 여기서도 바깥은 오브젝트를 다루는 OBJ, 안쪽은 형상을 만드는 SOP입니다.”

**멘트**

> “이번에는 `/stage`로 갑니다. 같은 박스를 보고 있어도 여기서는 USD 씬을 구성하는 LOP 노드를 씁니다. 재질을 다루는 `/mat`도 있고, 나중에는 `/stage`의 Material Library 안에서 MaterialX를 만들 겁니다. 자, 박스 형상을 고치려면 방금 본 어느 주소로 돌아가면 될까요?”

**확인**

참가자가 `/obj/day01_mesh` 안으로 직접 들어가 box1을 가리키면 다음으로 넘어간다.

## PDF 5쪽 · Context별 역할과 작업 위치

*10–12분 | 표를 보며 현재 씬의 경로 짚기*

| 용어 | 하는 일 | 현재 씬에서 보여줄 곳 |
| --- | --- | --- |
| OBJ · Object Operators | 오브젝트 단위의 위치·회전·크기, 카메라·조명 등을 관리 | /obj |
| SOP · Surface Operators | 점·면을 만들고 편집하며 UV·속성을 처리 | /obj/day01_mesh의 sphere1, box1, Transform |
| MAT · Material 네트워크 | 재질을 만들고 모아두는 공간 | /obj/matnet1 |
| VOP · VEX Operators | 연산을 노드로 연결하는 방식. 재질에서는 색·텍스처·거칠기 등을 연결 | /obj/matnet1/sphere 내부의 MaterialX 노드 |
| LOP · Lighting Operators | USD Stage의 Prim, 재질 바인딩, 조명, 카메라 등을 구성 | /stage/day01_sopimport |

> “박스를 통째로 배치할 때는 OBJ, 점이나 면을 고칠 때는 SOP로 들어갑니다. 재질을 보려면 matnet1을 열어 보세요. 여기서 sphere 재질 안으로 한 번 더 들어가면 색과 거칠기를 연결하는 노드가 보입니다. 마지막 줄의 LOP로 가면, 이렇게 만든 형상이 USD 씬 어디에 들어왔는지 확인할 수 있어요.”

**12–13분 · Render View에서 Mantra 시연**

강의 전 준비 · 1일차 시연 저장본에는 /obj/cam1이 있다. /out에서 Mantra 출력 노드를 만들고 Camera를 /obj/cam1로 지정한다. /obj/day01_mesh에서 OUT이 렌더 대상으로 설정됐는지 확인하고, 카메라에 구와 박스가 들어오는지 미리 한 프레임 테스트한다.

화면 · Build Desktop의 Scene View에서 재질 색을 먼저 보여 준다. Render View 탭을 열고, 탭이 없으면 팬의 + 메뉴에서 추가한다. 출력 노드 메뉴에서 방금 만든 Mantra 노드를 고른 뒤 카메라를 ROP Camera로 두고 Render를 누른다. 결과를 확인하고 Solaris Desktop으로 전환한다.

> “지금 Scene View에서 보이는 색은 뷰포트 미리보기예요. Render View에서 Render를 누르면 Mantra가 카메라와 조명을 기준으로 이미지를 계산합니다. 뷰포트에서 보이던 MaterialX 색이 이 렌더에서 하얗게 나올 수 있어요. Mantra는 이 MaterialX 셰이더를 읽지 못하거든요. Solaris 룩뎁에서는 MaterialX를 붙이고 Karma에서 색을 확인해 볼 겁니다.”

<a id="day01-05"></a>

## PDF 6쪽 · Solaris의 다섯 Pane

*13–17분 | 만든 과정과 만들어진 결과 읽기*

**화면**

Solaris로 돌아가 Network Editor에서 day01_sopimport를 선택한다. Scene Graph Tree에서 Day01 → Geometry → box를 펼쳐 선택한다.

**멘트**

> “노드 그래프에서 제가 누른 건 day01_sopimport입니다. 바로 옆 Parameters의 SOP Path를 보세요. 어떤 지오메트리를 읽었는지 적혀 있죠. Scene View에는 그 결과가 보입니다. 이번에는 트리에서 box를 클릭할게요. 방금 선택한 건 작업 노드였고, 지금 선택한 건 USD 씬 안의 박스입니다. 마야에서 Outliner로 대상을 찾고 Attribute Editor를 열어 보던 순서처럼, 여기서는 Scene Graph Tree로 대상을 찾고 Scene Graph Details에서 속성을 읽습니다.”

**따라 하기**

“각자 sphere를 골라 보세요. 선택한 줄의 전체 경로를 읽고, Details에서 points를 찾아 옆 사람에게 보여 주세요.” 선택이 어긋나면 두 사람이 같은 LOP 결과를 보고 있는지 먼저 확인한다.

<a id="day01-06"></a>

## PDF 7쪽 · Pane과 Network 조작

*17–21분 | 노드 선택과 표시 결과 구분*

**멘트**

> “Desktop 메뉴에서 Build와 Solaris를 번갈아 보세요. 바뀌는 건 창 배치입니다. 이제 `/obj/day01_mesh`로 들어가 네트워크 빈 곳에 커서를 두고 Tab을 눌러 Box를 검색해 보세요. Esc로 닫고 기존 box1 위에서 가운데 버튼을 눌러 보겠습니다. 이 노드가 만드는 형상 정보를 여기서 읽을 수 있습니다.”

**따라 하기**

“box1 이름을 클릭하면 Parameters가 바뀝니다. 이번엔 노드 오른쪽의 파란 Display Flag를 켜세요. 뷰포트에서 어느 단계의 결과를 보는지가 바뀝니다. 선택한 노드와 파란 플래그가 있는 노드를 각각 손으로 짚어 보세요.” SOP 결과를 볼 때는 Scene View도 해당 SOP 작업 위치를 따르는지 확인한다.

<a id="day01-07"></a>

## PDF 8쪽 · Sphere와 Box 실습

*21–34분 | 한쪽만 수정하고 결과까지 따라가기*

**화면**

기본 연결 저장본 backup/Day01_Interface_bak1.hip 창에서 `/obj/day01_mesh`를 연다. PDF는 모식도이므로 transform_box에서 실제 연결선을 따라 merge1과 OUT까지 짚는다.

**멘트**

> “빈 Geometry에서 만든다면 Tab으로 Sphere와 Box를 하나씩 놓고 각각 Transform에 연결합니다. 준비된 파일에서는 그다음부터 해 볼게요. box1에 Display Flag를 켠 다음 transform_box로 옮겨 보세요. 박스가 오른쪽으로 가면서 커지죠. Parameters를 보면 Translate X는 1.5, Uniform Scale은 1.5입니다. 반대쪽 transform_sphere의 X는 −1.5예요.”

**따라 하기**

“먼저 OUT에 Display Flag를 켜서 둘 다 보이게 하세요. 이제 transform_box를 선택해서 Translate X만 1.5에서 2.5로 바꿔 봅시다. 구까지 따라갔나요? 어느 가지를 바꿨는지 연결선을 따라가 보세요. X를 다시 1.5로 돌려놓겠습니다.” 조작과 비교에 2분을 준다.

**화면 전환**

기본 저장본에서 merge1과 OUT에 차례로 Display Flag를 켠다. 두 도형이 함께 보이는 것을 확인하고 1일차 시연 저장본 창으로 전환한다. 같은 네트워크에서 박스 쪽 연결선만 따라간다.

**멘트**

> “두 줄이 merge1에서 만납니다. 마야에서 Edit Mesh → Merge를 쓰면 가까운 버텍스를 한 점으로 합치죠. Houdini에서는 그 작업을 Fuse SOP로 합니다. 여기서 쓰는 Merge SOP는 마야의 Mesh → Combine에 가까워요. 구와 박스를 한 출력으로 보내고, 각 도형의 점과 면은 그대로 유지합니다.”
>
> “이제 1일차 시연 저장본에서 박스 쪽 name1을 눌러 볼게요. Name SOP가 박스의 면에 name 값을 box로 기록합니다. 구 쪽 name2는 sphere를 기록해요. 두 도형을 한 출력으로 넘겨도 Solaris에서 어느 면이 박스에 속하고 어느 면이 구에 속하는지 구분할 수 있게 해 두는 거예요.”
>
**UV 확인과 재질 바인딩**

1일차 시연 저장본의 /obj/day01_mesh에서 uv_box를 표시한다. Scene View 위에서 Space + 5로 UV View를 열고 박스의 UV 섬을 확인한다. 텍스처 파일이 있는 예제에서는 UV 메뉴에서 배경 이미지를 선택해 타일과 섬을 함께 볼 수 있다.

> “텍스처를 연결하기 전에 마야 UV Editor에서 하던 것처럼 UV 섬이 어느 타일에 놓였는지 확인할게요. 지금 박스 재질은 Base Color 값만 써서 화면에 겹쳐 볼 텍스처 이미지가 없어요.”

Space + 1로 원근 뷰에 돌아온다. 박스 가지의 material2에서 /obj/matnet1/box가 지정된 곳을 짚고 OUT을 다시 표시한다.

> “UV는 이미지의 어느 위치를 읽을지 정해 주고, 재질 바인딩은 어느 도형에 어떤 재질을 쓸지 정해 줍니다. 여기서는 박스에 어떤 재질을 지정했는지 확인했어요. 다음 장에서 그 박스가 USD Stage의 어느 경로에 들어오는지 볼게요.”

> “두 도형은 각각 재질 노드를 거쳐 merge1에서 만나고, CHECK_VERTEX_UV를 지나 OUT으로 나갑니다. /stage에서 day01_sopimport의 SOP Path를 보면 /obj/day01_mesh/OUT을 읽고 있죠. 이 노드는 name 값을 읽어 /Day01/Geometry 아래에 box와 sphere를 각각 만듭니다. 트리에서 경로를 가진 항목 하나를 Prim이라고 불러요. 우리 박스는 /Day01/Geometry/box에 있는 Mesh Prim입니다. 다음 장에서 그 경로를 직접 찾아볼게요.”

**확인**

둘씩 짝을 지어 한 명은 박스를 옮긴 노드, 다른 한 명은 Solaris가 읽는 출력 노드를 찾아 준다. 분리된 `/obj/geo1`의 box1을 열었다면 `/obj/day01_mesh`로 돌아간다.

<a id="day01-08"></a>

## PDF 9쪽 · SOP Geometry에서 USD Prim으로

*34–41분 | 동료에게 박스 주소 전달하기*

**멘트**

> “길잡이 왼쪽의 Point는 점이고 P는 그 점의 위치입니다. SOP의 Primitive는 폴리곤 메시라면 면 하나일 수 있어요. 오른쪽 USD의 Prim은 씬에서 경로를 가진 요소입니다. 여기서는 박스의 여러 면이 하나의 Mesh Prim으로 보입니다. 그래서 박스 전체를 전달할 때는 면 번호 대신 트리의 경로를 읽습니다.”

**화면**

day01_sopimport의 경로 접두사 `/Day01/Geometry`와 경로에 사용하는 속성 name을 짚고 Scene Graph Tree로 이동한다.

**멘트**

> “슬라이드의 `/PigA/Geometry/body`는 캐릭터 예시입니다. 우리 파일에서는 앞부분 `/Day01/Geometry` 뒤에 각 도형의 이름이 붙습니다. 룩뎁 담당자가 박스 주소를 물으면 뭐라고 보내실 건가요?” 답할 시간을 준다. “네, `/Day01/Geometry/box`입니다. 이번에는 `/Day01/Geometry/sphere`를 골라 보세요. Details에서 points를 찾아보면 형상이 어떤 점들로 구성되는지도 확인할 수 있습니다.”

**인계 연습**

> “둘이 한 팀으로 해 볼게요. 모델 담당자는 1일차 시연 저장본에서 transform_box의 Translate X를 2.5로 바꾸고, 룩뎁 담당자는 같은 창에서 /stage로 가 보세요. 박스 위치가 바뀌었나요? 트리에서 읽은 주소도 바뀌었나요? 위치는 달라져도 이름과 상위 경로를 유지했으니 같은 주소로 찾을 수 있죠. 다음 작업자가 이 경로로 재질을 지정했다면, 모델을 다시 넘길 때도 그 경로가 유지되는지 확인해 주세요.”

확인 후 Translate X를 1.5로 복원한다.

> “앞에서 Scene View와 Mantra 렌더의 색을 따로 확인했죠. 이번에는 Scene Graph Tree에서 그 재질을 붙일 USD Prim의 경로를 확인했습니다.”

<a id="day01-09"></a>

## 마무리 확인

*41–45분 | 수정한 노드와 USD 경로 확인*

**마지막 실습**

“먼저 박스 위치를 바꿨던 노드를 각자 찾아 주세요. 그다음 `/stage`로 돌아가 박스를 선택하고, 트리에서 박스의 전체 경로를 옆 사람에게 읽어 주세요.” 1분간 기다린다. 진행자는 `transform_box`와 `/Day01/Geometry/box`를 확인한다. 시간이 남으면 Solaris가 읽는 SOP 출력 경로인 `/obj/day01_mesh/OUT`도 짚는다.

**마침**

> “오늘 여러분은 박스의 위치를 고치는 곳에서 출발해서, 다른 사람이 그 박스를 찾을 수 있는 USD 주소까지 따라왔습니다. 다음 시간에는 Sphere와 Box 자리에 마야에서 만든 모델을 가져옵니다. 그때도 가장 먼저 모델이 어디로 들어왔고, Stage에서 어떤 이름으로 보이는지부터 같이 확인하겠습니다.”
