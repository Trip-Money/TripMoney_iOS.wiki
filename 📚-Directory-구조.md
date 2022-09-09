# 📚 파일 구조

```bash
├── Global
│   ├── Base
│   ├── Extension
│   ├── Literal
│   ├── Resource
│   ├── Supports
│   ├── UIComponent
│   └── Utils
├── Network
│   ├── API
│   ├── APIService
│   ├── Foundation
│   ├── Mock
│   ├── Model
│   └── Serviceable
└── Screens
    ├── SupportingView (폴더)
    ├── View.swift
    └── ViewModel.swift
```
## Global

- Base: BaseViewController, BaseCollectionViewController 의 파일이 들어갑니다.
- Literal: 이미지를 관리하기 편하도록 enum 형태로 이미지를 관리합니다.
- Resource: Asset 이나 글꼴 등을 관리합니다.
- Supports: Info.plist, SceneDelegate, AppDelegate를 넣습니다.
- UIComponent: 널리 사용되는 UIComponent들을 만들어 두는 곳입니다. 
- Utils: SwiftUI Preview등 IF DEBUG 관련 코드를 넣어둡니다.

## Network

- API: Endpoint들을 관리하는 파일들을 넣습니다.
- APIService: API Service를 하기위한 코드를 넣습니다.
- Foundation: API로 받아오는 상태값 등을 정의하는 파일들을 넣습니다.
- Mock: Json 파일, 목데이터
- Serviceable: API 연결관련 프로토콜 정의

## Screens

- SupportingView: CollectionViewCell 같이 뷰를 돕는 파일들을 넣는 곳입니다.
- 각 해당한는 뷰 별 폴더를 만든 후, 그 안에 View와 ViewModel을 넣습니다. 
- 🔥 MVVM 구조를 사용할지 여부에 대해서 논의가 필요합니다!