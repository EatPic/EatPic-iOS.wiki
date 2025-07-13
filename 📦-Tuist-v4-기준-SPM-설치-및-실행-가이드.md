**EatPic 프로젝트는 Tuist v4**를 사용하여 협업하고 있습니다. 모든 외부 라이브러리는 **SPM(Swift Package Manager)** 기반으로 설치하며, Tuist의 종속성 관리 기능을 통해 프로젝트에 통합됩니다.

## **1. SPM 라이브러리 추가 방법**

Tuist v4에서는 외부 라이브러리(SPM)는 `Tuist/Package.swift` 파일에 선언합니다.

<img width="1000" height="270" alt="image" src="https://github.com/user-attachments/assets/33b61189-6a18-45fd-a3db-ef66c28d9432" />


```swift
let package = Package(
    name: "EatPic-iOS",
    dependencies: [
        .package(url: "https://github.com/Moya/Moya", .upToNextMajor(from: "15.0.3")),
        .package(url: "https://github.com/Alamofire/Alamofire", .upToNextMajor(from: "5.7.1")),
        .package(url: "https://github.com/kakao/kakao-ios-sdk", .upToNextMajor(from: "2.24.4")),
        .package(url: "https://github.com/onevcat/Kingfisher", .upToNextMajor(from: "8.3.3")),
    ]
)
```

> 여기서는 의존성을 **등록만** 해줍니다. 아직 타겟에 연결된 것은 아닙니다.
> 

---

## **2. Tuist 기본 명령어 (v4 기준)**

| **목적** | **명령어** | **설명** |
| --- | --- | --- |
| Tuist 최신화 | tuist install | 지정된 경로에 SPM 종속성을 설치 |
| 프로젝트 생성 | tuist generate | .xcworkspace 생성 및 통합 |
| Xcode 열기 | open EatPic-iOS.xcworkspace | 반드시 .xcworkspace 열기 |
| Makefile 실행 | make generate | 내부적으로 SwiftLint를 BuildPhase에 포함 시키며 tuist generate 자동 실행(추후 tuist install도 함께 포함시킬 예정) |

---

## **3. 타겟에 의존성 연결하기 (Project.swift)**

```swift
dependencies: [
    .external(name: "Alamofire"),
    .external(name: "Moya"),
    .external(name: "Kingfisher"),
    .external(name: "KakaoSDKUser"),
]
```

- .external(name:)은 **Package.swift에 선언된 SPM 라이브러리를 참조**합니다.
- 이름은 **해당 라이브러리의 Product name** 과 일치해야 합니다.

---

## **4. Info.plist 설정 및 시크릿 키 등록 방법**

### **📌 Info.plist에 권한 설정 추가하기**

Project.swift에서 .extendingDefault를 사용해 Info.plist를 확장할 수 있습니다.

```swift
infoPlist: .extendingDefault(
    with: [
        "NSCameraUsageDescription": "앱에서 사진 촬영을 위해 카메라를 사용합니다.",
        "NSLocationWhenInUseUsageDescription": "현재 위치를 기반으로 식당을 추천합니다.",
        "UILaunchScreen": [
            "UIColorName": "",
            "UIImageName": "",
        ],
    ]
)
```

---

### **🔐 Secret.xcconfig에서 API Key 사용하기**

1. .xcconfig 파일 생성 (Configurations/Secret.xcconfig):
    
    ```
    API_KEY=your_api_key_here
    ```
    
2. Project.swift에 환경 변수로 등록
    
    ``` swift
    base: [
      "API_KEY": "$(API_KEY)"
    ]
    ```
    
    해당 구문을 `Project.swift` 내에 있는 `settings`에 포함시켜줍니다.(순서 중요!)
    
    <img width="700" height="302" alt="image" src="https://github.com/user-attachments/assets/3f643dde-6c76-40c3-b582-5e63d0fea7ea" />

    
   ```swift
   settings: .settings(
        base: [
            "API_KEY": "$(API_KEY)"
        ],
        configurations: [
            .debug(name: "Debug", xcconfig: "./EatPic-iOS/Resources/Secrets.xcconfig"), 
            .release(name: "Release", xcconfig: "./EatPic-iOS/Resources/Secrets.xcconfig"), 
        ]
    )
    ```

    
3. Info.plist에 등록:
    
    ```swift
    infoPlist: .extendingDefault(
        with: [
    	"NSCameraUsageDescription": "앱에서 사진 촬영을 위해 카메라를 사용합니다.",
            "NSLocationWhenInUseUsageDescription": "현재 위치를 기반으로 식당을 추천합니다."
            "UILaunchScreen": [
                "UIColorName": "",
                "UIImageName": "",
            ],
            "API_KEY": "$(API_KEY)"
        ]
    )
    ```
    
4. Project.swift 수정 후 터미널에서 make generate 실행
    
    ```bash
    $ make generate
    ```
    
    그럼 아래와 같이 info.plist에 내용이 반영됩니다.
    
    <img width="2000" height="800" alt="image" src="https://github.com/user-attachments/assets/45d739f2-53d2-4af1-975c-3bc1d2f5ed63" />

5. 앱 코드에서 읽기(Utilities/Config.swift)
    
    ```swift
    static let apiKey: String = {
        guard let apiKey = Config.infoDictionary["API_KEY"] as? String else {
            fatalError()
        }
        return apiKey
    }()
    ```
    
<img width="1800" height="700" alt="image" src="https://github.com/user-attachments/assets/b606dfbe-ff9b-4321-89ac-98d25d496e1d" />

    

---

## 5. 정리

### SPM 추가한 경우 해야 할 명령어

Package.swift에 SPM 라이브러리를 추가하고, Project.swift에 타겟을 등록한 경우를 말합니다.

```bash
$ tuist install # SPM 라이브러리 설치
$ make generate # SwiftLint와 함께 xcworkspace을 통해 Xcode 실행
```

### SPM을 추가하지 않은 모든 경우

Info.plist에 권한 설정, settings에 API_KEY를 추가한 경우 등 모든 경우

```bash
$ make generate
```

단, 새롭게 git clone을 하는 경우에는 새롭게 다 세팅해줘야 합니다(tuist install, tuist generate, make generage) → 이 경우에는 물어보면 같이 해결해 드릴게요.

## **📎 참고 링크**

- [Tuist 공식 문서](https://docs.tuist.io/)
- [SPM 공식 문서](https://developer.apple.com/documentation/swift_packages)
- [Tuist GitHub](https://github.com/tuist/tuist/discussions)