# About Project
SSE_BIM4D 프로젝트는 Smart Safety Education의 약자로 4D-BIM 데이터를 활용한 건설현장 안전교육 콘텐츠를 개발하는 프로젝트 입니다.

현재 Windows Desktop 플랫폼을 타겟으로 개발 진행중에 있습니다.

# 프로젝트 환경 정보
* 본 프로젝트는 **Unity 2020 3.11f1** 버전에서 개발하고 있으며 **Unity Pro**와 **Unity Reflect Devlop**제품의 라이센스가 필요합니다.

* Unity Reflect의 기능 활용을 위해 Reflect 측의 설치 가이드에 따라 해당 프로젝트를 clone 후, 추가 기능들을 포함하는 방식으로 개발이 진행되었습니다.
자세한 사항은 Unity Reflect의 [Develop Documentation](https://docs.unity3d.com/reflect/Develop/Start_coding_with_Unity_Reflect.html)을 참조하기 바랍니다.

* **[중요]** 프로젝트 실행 시 전체 Reflect 구성 요소들의 복잡한 연결구조로 인해 각 기능들을 실행 제외가 아닌, Canvas 비활성화 등의 방식으로 프로세스를 콘트롤하고 있습니다. 
따라서 현재 콘텐츠 실행에 불필요한 기능들 또한 함께 포함되어 있으며, 각 기능들의 수정 또는 추가시 비활성화된 구성 요소들의 확인 및 주의가 필요합니다.

* 본 프로젝트에서는 **URP 방식**의 렌더링 프로세스를 적용하고 있으며 Shader와 관련된 기능 개발 중 참조 바랍니다.