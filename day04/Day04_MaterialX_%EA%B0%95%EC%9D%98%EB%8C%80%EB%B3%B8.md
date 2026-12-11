# Day04 · MaterialX 강의 대본

**목표:** 직접 재질 제작 → 외부 MaterialX Reference → Prim 선택 → 텍스처 경로 수정 → USDA 출력 및 검증
**권장 시간:** 45분 (복습 4분 / 직접 제작 19분 / 외부 재질 13분 / 출력·검증 9분)

## 01. 지난 시간 복습

[Day03 파일을 열고 Variant를 변경한다.]

지난 시간에 작업했던 파일을 꺼내볼까요?

해당 파일에는 두 가지 Material Binding을 Variant로 설정해 보았습니다. 두 재질을 만들 때 SOP에서 만들어 둔 front_mask Attribute를 가져와 신발의 앞코에 다른 색을 적용했었죠?

지난 시간에는 USD Stage에서 어떤 재질을 어디에 할당하는지를 살펴봤다면, 오늘은 재질 내부로 들어가서 실제 셰이딩을 구성해 보겠습니다. 그리고 이미 만들어진 재질을 가져와 수정하고 저장하는 과정까지 해볼게요.

## 02. MaterialX란 무엇인가요?

[Material Library 생성 → USD MaterialX Builder 생성 → 내부 진입.]

MaterialX는 재질을 구성하는 노드, 값, 연결 관계를 공통된 형식으로 표현하는 공개 표준입니다.

마야에서 Arnold로 가죽의 색, 거칠기, 노멀 등을 연결해 보셨죠? 이런 구성 자체를 공통된 형태로 재사용할 수 있는 방식이라고 생각하시면 됩니다.

회사에서 가죽 재질을 한 번 잘 만들어 두면 다음 작업자는 처음부터 재질을 만드는 대신 필요한 텍스처와 값만 변경해서 사용할 수 있겠죠. MaterialX를 지원하는 다른 툴이나 렌더러에서도 재사용할 수 있습니다. 다만 지원 노드나 렌더러의 구현에 따라 결과는 달라질 수 있습니다.

먼저 Material Library를 생성하고 그 안에 USD MaterialX Builder를 만들어 보겠습니다. 내부로 들어가면 MtlX Standard Surface가 있습니다. 마야의 aiStandardSurface와 유사한 역할을 합니다. Base, Specular, Transmission, Subsurface, Coat 같은 익숙한 항목들이 보이죠?

오늘은 신발 텍스처를 하나씩 연결하면서 작업해 보겠습니다.

## 03. Base Color — Image, UDIM, Color3

[MtlX Image 생성 → Base Color 텍스처 지정 → 타일 번호 1001을 <UDIM>으로 변경.]

마야에서는 File 노드로 이미지를 가져왔죠? MaterialX에서는 MtlX Image 노드를 사용합니다.

Base Color 이미지를 가져오고 UDIM 타일 번호를 <UDIM>으로 변경해 주겠습니다.

여기서 마야와 조금 다른 점이 있습니다. 마야에서는 Color Space를 설정한 다음 Out Color, Out Alpha 등 필요한 출력 포트를 선택했었죠?

MaterialX의 Image 노드에는 Signature라는 옵션이 있습니다. 이미지에서 읽어온 값을 어떤 데이터 타입으로 출력할지 지정하는 옵션입니다.

지금 가져온 이미지는 Base Color입니다. 색을 표현하려면 R, G, B 세 가지 값이 필요하겠죠? 그래서 Color3를 선택하겠습니다.

[Signature Color3 → Standard Surface Base Color에 연결. Assign Material로 신발에 할당하여 결과 확인.]

예를 들어 (1, 0, 0)은 빨간색입니다. 이렇게 연결하면 신발의 위치마다 텍스처에 담긴 색상이 적용됩니다.

기습 질문: Color3가 RGB라면 Color4는 무엇일까요?
[답변을 기다린다.]
네, Alpha가 추가된 RGBA입니다.

## 04. Specular Roughness — Float

[같은 조명 아래 Roughness 값을 0.1 → 0.5 → 0.9로 변경한다.]

이번에는 색을 그대로 두고 Roughness만 변경해 보겠습니다. 값이 낮으면 반사가 좁고 또렷하고, 높으면 넓고 흐릿하게 퍼지죠?

그렇다면 Roughness를 표현하는 데 RGB 세 값이 필요할까요? 얼마나 거친지를 나타내는 숫자 하나면 충분합니다. 이런 실수 하나를 Float라고 합니다.

[MtlX Image → Roughness 맵 → Signature Float → Specular Roughness.]

이번에는 단일 채널 Roughness 이미지를 가져오고 Float로 설정하겠습니다.

마야에서도 Roughness나 Metalness는 일반적으로 Raw로 설정했었죠? 색이 아닌 수치 데이터를 담고 있기 때문입니다.

Color Space는 색상 값을 어떻게 해석할지, Signature는 어떤 타입으로 값을 출력할지에 대한 설정입니다. 두 개념은 구분해 주세요.

[강사용 메모: Solaris UsdMaterialX는 Color Space 파라미터 지원에 제한이 있어 Maya와 동일한 수동 설정 방식이라고 설명하지 않는다.]

## 05. Normal — Vector3

[Normal Map 이미지를 보여주고 MtlX Image를 생성한다.]

노멀맵은 보라색 RGB 이미지처럼 보이는데요. 이것도 Color3로 가져오면 될까요?

Color3와 Vector3는 모두 숫자가 세 개입니다. 하지만 (1, 0, 0)이 Color3에서는 빨간색이라면, 방향 벡터로 읽을 때는 X축의 양의 방향이 됩니다.

노멀맵은 색이 아니라 표면 방향에 관한 정보를 담고 있습니다. 그래서 Vector3로 가져오겠습니다. 컬러 변환으로 방향 데이터가 변하지 않도록 하는 의미도 있습니다.

[Signature Vector3 → MtlX Normalmap → Standard Surface Normal.]

그리고 중간에 MtlX Normalmap을 연결하겠습니다. 이미지에 인코딩된 방향 값을 셰이딩에 사용할 노멀로 변환하는 역할입니다.

[노멀 연결 전후 비교.]

실제 모델링이나 실루엣은 그대로지만, 표면이 빛에 반응하는 방향이 달라지면서 가죽의 미세한 굴곡이 표현됩니다.

Roughness는 반사가 퍼지는 정도, Normal은 셰이딩에서 표면이 빛을 받는 방향을 바꾼다는 차이가 있습니다.

## 06. UV — Vector2 / 마스크 복습

[Image의 Texcoord 포트와 Scene Graph Details의 primvars:st 확인.]

지금까지 UV를 따로 연결하지 않아도 텍스처가 정상적으로 적용되었죠? MtlX Image는 기본적으로 USD의 primvars:st를 참조합니다.

Texcoord 입력은 Vector2입니다. U와 V라는 두 개의 숫자로 이미지에서 어디를 읽을지 결정하는 것입니다. 오늘은 기본 UV 좌표를 그대로 사용하겠습니다.

[Leather_B의 Geometry Property Value → Mix 확인.]

지난 시간의 front_mask도 같은 원리입니다. Geometry Property Value에서 Float로 읽어 Mix에 연결했었죠? 색 두 개는 Color3이고, 두 색을 섞는 비율은 Float입니다.

같은 노드 안에서도 포트마다 받는 데이터 타입이 다릅니다. 처음 보는 노드도 입력과 출력 타입부터 확인하면 됩니다.

| 타입 | 의미 | 예시 |
|---|---|---|
| Float | 실수 하나 | Roughness, Metalness, Mask |
| Color3 | RGB 색 | Base Color |
| Color4 | RGBA | Alpha 포함 이미지 |
| Vector2 | 두 성분 | UV |
| Vector3 | 세 성분 | Normal Map |

[시간이 남으면 가죽 Metalness 0, 고무 Roughness 높게, 금속 버클 Metalness 1을 비교.]

재질이 달라져도 입력 타입은 같습니다. 달라지는 것은 값과 텍스처입니다.

## 07. 외부 MaterialX 재질 사용하기 — AMD MaterialX Library

[AMD MaterialX 라이브러리에서 다운로드한 재질 패키지를 보여준다. 압축을 풀어 .mtlx 파일과 텍스처 폴더를 확인한다.]

지금까지는 재질을 직접 만들어 봤습니다. 그런데 이미 만들어진 재질이 있다면 매번 노드를 하나씩 연결할 필요가 있을까요?

이번에는 AMD MaterialX 라이브러리에서 내려받은 재질을 사용해 보겠습니다. 패키지를 열어보면 .mtlx 파일과 텍스처가 있습니다. .mtlx는 단순 이미지가 아니라 재질의 노드와 입력값, 연결을 표현하는 파일입니다.

[Stage에서 Reference LOP 생성 → Reference File에 .mtlx 지정.]

이번에는 Material Library 내부로 들어가는 대신 Reference LOP에서 외부 MaterialX 재질을 USD Stage에 가져오겠습니다.

[Reference Primitive 선택 메뉴에서 실제 Material Prim을 하나 선택한다. Primitive Path에 예시 /materials/AMD_Leather 지정.]

파일 전체를 가져오는 것이 아니라 Reference Primitive에서 원하는 Material Prim만 선택하겠습니다.

Reference Primitive는 원본에서 무엇을 가져올지, Primitive Path는 현재 Stage의 어디에 배치할지를 정합니다. 두 경로의 역할이 다른 것이 중요합니다.

[Scene Graph Tree에서 가져온 Material Prim을 펼친다.]

우리가 직접 만들었던 Image, Standard Surface와 비슷한 구성들이 Shader Prim으로 들어온 것을 확인할 수 있습니다. 새로 노드를 하나씩 연결하지 않아도 재질을 사용할 수 있게 되었습니다.

[Assign Material LOP → 신발 Mesh Prim 선택 → Material Path에 가져온 재질 지정 → 뷰포트 확인.]

재질을 Stage에 가져오는 것과 Mesh에 할당하는 것은 별개입니다. 기존처럼 Assign Material을 통해 신발에 연결하겠습니다.

## 08. 가져온 재질의 텍스처 경로 수정 — Override

[Scene Graph Tree에서 Material을 펼치고 Base Color Image Shader Prim 선택. Scene Graph Details에서 inputs:file 확인.]

외부에서 다운받은 재질은 텍스처 경로가 원본 폴더나 상대 경로를 기준으로 되어 있을 수 있습니다. 회사에서는 프로젝트별 경로나 공용 서버의 텍스처 경로를 사용해야 할 수도 있죠.

여기 Image Shader의 inputs:file을 보면 실제 텍스처 경로를 확인할 수 있습니다. 이 경로를 바꾸기 위해 원본 .mtlx 파일까지 수정할 필요는 없습니다.

[Reference 또는 Assign 뒤에 Edit Material Properties LOP 생성 → Primitives에 해당 Image Shader Prim 선택 → Create Parameters.]

이 노드에서 해당 Shader Prim의 입력 파라미터를 가져오겠습니다. 그리고 file에 해당하는 파라미터의 편집을 활성화하고 새로운 경로를 입력합니다.

[예시: /project/textures/leather_basecolor.<UDIM>.exr. 실제 존재하는 파일을 사용한다. 기존 맵을 새 위치에 복사해 경로만 바꿔도 된다.]

UDIM을 사용한다면 <UDIM> 토큰을 유지하겠습니다. Roughness와 Normal도 필요한 경우 동일한 방법으로 바꿉니다.

[Scene Graph Details에서 변경된 inputs:file 확인. Edit 노드 Bypass 전후 비교.]

지금 중요한 점은 AMD에서 다운받은 원본 .mtlx 파일을 직접 수정한 게 아니라는 것입니다. 원본 재질은 Reference로 남겨두고, 현재 USD에 변경할 값만 Override했습니다.

Edit 노드를 우회하면 원래 값이 돌아오는 것도 확인해 보겠습니다.

이 방법을 사용하면 기존 재질을 여러 에셋에서 공유하면서 에셋마다 텍스처 경로나 필요한 파라미터만 다르게 사용할 수 있습니다.

[강사용 보충]
- inputs:file이 Material 인터페이스 등 다른 입력에 연결되어 있다면 연결된 원본 입력을 추적해서 수정한다.
- 노드 연결 자체를 수정하려면 Edit Material Network LOP → Material Path → Load → 내부 그래프 수정. 변경할 파라미터의 편집 체크박스를 활성화한다.
- 단순히 텍스처 경로만 바꿀 때는 Edit Material Properties가 더 간단하다.
- 실제 Shader Prim명과 경로는 다운로드한 재질의 구조에 따라 다르다.

## 09. USD ROP으로 저장하기 — USDA 검증

[최종 Stage 뒤에 USD ROP 또는 ROP USD Output LOP 생성.]

지금까지 직접 만든 재질, 외부에서 가져온 재질, 수정한 텍스처 경로까지 모두 Stage에 구성했습니다. 이제 이 데이터를 USD 파일로 저장해 보겠습니다.

Output File을 $HIP/usd/day04_shoe.usda로 지정하겠습니다.

USDA는 USD의 데이터를 사람이 읽을 수 있는 텍스트 형식으로 표현한 파일입니다. 렌더 이미지가 아니라 Stage의 구조와 데이터를 저장하는 것입니다.

[정적 신발이므로 현재 프레임 출력. Save Style: Flatten Implicit Layers(Reference 보존) → Save to Disk.]

이번에는 외부 Reference를 보존하면서 수정한 값을 저장해 보겠습니다.

[텍스트 에디터에서 USDA 열기.]

여기서는 세 가지를 확인해 볼게요.

첫 번째, 우리가 만든 Material과 Shader가 어디에 정의되어 있는지 확인합니다. Material Prim 안에서 Shader, info:id, inputs와 .connect 연결을 찾아보겠습니다.

두 번째, 신발 Mesh에 어떤 재질이 할당되었는지 material:binding을 찾아봅니다. Variant 안이나 상위 Prim에 할당되어 있다면 해당 위치에서 확인합니다.

세 번째, 외부에서 가져왔던 MaterialX Reference와 변경한 텍스처 경로가 실제로 기록되었는지 살펴보겠습니다.

[아래 코드는 구조 이해를 위한 예시이며 실제 경로와 이름은 출력 결과를 확인한다.]

```usda
#usda 1.0

def Scope "materials"
{
    def Material "AMD_Leather" (
        prepend references = @./library/leather.mtlx@</MaterialX/Materials/Leather>
    )
    {
        over "BaseColorImage"
        {
            asset inputs:file = @../textures/leather_basecolor.<UDIM>.exr@
        }
    }
}
```

여기에 Reference 경로가 보이고, Image Shader의 inputs:file에 우리가 수정한 텍스처 경로가 기록되어 있죠? 원본 재질을 그대로 참조하면서 변경한 부분만 작성된 것입니다.

[두 번째 파일 day04_shoe_flat.usda를 Save Style: Flatten Stage로 별도 출력하여 비교한다.]

Reference를 보존한 파일에서는 원본의 모든 Shader가 펼쳐져 있지 않을 수 있지만, Flatten Stage로 출력하면 합성된 최종 Material과 Shader 정의, 입력값, 연결이 어떻게 구성되는지 텍스트에서 직접 확인할 수 있습니다.

다만 Flatten Stage는 레이어나 Reference, Variant의 원래 편집 구조를 그대로 유지하는 방식은 아닙니다. 또한 텍스처 이미지 자체가 USD 안에 내장되는 것도 아닙니다. 외부 파일 경로에는 계속 접근할 수 있어야 합니다.

[새 Stage에 저장한 USDA를 Sublayer로 불러오거나, 적절한 Prim을 지정해 Reference한다.]

마지막으로 새 Stage에서 이 USD를 불러와 재질과 바인딩, 수정한 텍스처 경로가 정상적으로 적용되는지 확인하겠습니다.

텍스트 구조를 읽는 것과 실제로 Stage에 다시 구성되는 것을 확인하는 것, 둘 다 중요합니다.

## 10. 마무리

오늘은 신발 재질을 직접 구성하면서 데이터 타입을 알아보고, 외부 MaterialX 파일을 Reference로 가져와 필요한 Prim을 선택하고 일부 속성을 수정했습니다. 마지막으로 USD로 저장하고 내부 구조와 재사용 결과를 검증했습니다.

이 흐름이 회사에서 Material을 라이브러리화하고 여러 에셋에 재사용하는 작업과 연결됩니다. 원본을 유지하면서 필요한 부분만 변경할 수 있다는 것이 USD와 MaterialX를 함께 사용하는 장점 중 하나입니다.

## 강사용 메모 및 준비 체크리스트

- [ ] Day03 파일, Variant 2종, front_mask
- [ ] Base Color / 단일 채널 Roughness / Normal UDIM 맵
- [ ] AMD 패키지의 .mtlx와 텍스처 압축 해제, 사전 Reference 테스트
- [ ] Reference할 실제 Material Prim 경로 확인
- [ ] 경로 변경 시연을 위한 실제 텍스처 복사본
- [ ] Image Shader Prim 및 inputs:file 위치 확인
- [ ] 동일한 조명에서 Roughness와 Normal 효과를 각각 비교
- [ ] 출력 폴더 준비 및 Reference 보존/Flatten Stage 두 결과 비교
- [ ] USDA 검색 키워드: references, inputs:file, material:binding, info:id, .connect
- [ ] 새 Stage에서 재로드하여 확인

Float 자체는 0~1로 제한되지 않는다. 채널 패킹 이미지는 원하는 채널을 분리해 Float 포트에 연결한다. 외부 텍스처가 존재하는지, 출력 후 상대 경로가 올바른지 확인한다.

## 참고 문서

- Using MaterialX in Solaris: https://www.sidefx.com/docs/houdini/solaris/materialx.html
- MtlX Image: https://www.sidefx.com/docs/houdini/nodes/vop/mtlximage.html
- Edit Material Properties: https://www.sidefx.com/docs/houdini/nodes/lop/editmaterialproperties.html
- Edit Material Network: https://www.sidefx.com/docs/houdini/nodes/lop/editmaterial.html
- Solaris Jumpstart: https://www.sidefx.com/docs/houdini/solaris/jumpstart.html
