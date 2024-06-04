# Introduction

- 파이어베이스는 모바일 및 웹 애플리케이션 개발 플랫폼입니다.
- 앱에 고해상도 사진을 넣게 되면 사용자가 앱에 접속할 때마다 많은 데이터가 소모될 것입니다. 따라서 썸네일을 사용해야 합니다.
- Extensions Marketplace에는 개발자가 개발하고자 하는 수많은 기능들이 이미 구현되어 있습니다. Resize Images는 썸네일을 생성해주는 기능입니다.
- App Check는 개발자가 의도하지 않은 접근을 막아주는 기능입니다.
- 지금까지 작성한 Flutter Dart 코드는 스마트폰에서 동작하는 것입니다. 서버에서 동작하는 것이 아닙니다. 이러한 주체를 잘 구분해야 합니다.
- 파이어베이스는 serverless입니다. 물리적인 서버는 있지만 개발자가 서버를 관리할 필요가 없습니다. Serverless는 서버를 계속해서 켜두고 있지 않기 때문에 사용할 때만 요금을 냅니다.
- Hosting은 파일을 올리는 곳입니다.
- Google Analytics는 이용자 통계입니다.
- A/B Testing은 개발팀 내에서 의견이 A, B로 갈렸을 때 A, B 중 무엇이 더 좋은지 실험해볼 수 있는 기능입니다.
- Cloud Messaging은 카카오톡에 사용되는 push notification입니다.
- Remote Config는 클라우드에 저장하는 변수 값입니다. 이를 사용하여 현재 사용 중인 앱이 최신 버전인지 아닌지를 검사하고 최신 버전으로 업데이트할 것을 강요할 수 있습니다.
- FirebaseAuth.instance는 지구 반대편에 있을 수도 있는 클라우드에서 인스턴스를 가져오는 코드입니다. 사용자가 스마트폰에 입력하는 TextEditingController의 현재 내용을 email, password 자리에 전송하면 되는 것입니다.
- Objective-C는 예전에 iOS를 개발할 때 사용한 언어입니다. 그러나 이는 사용이 불편하여 Swift라는 언어를 새로 만들었습니다. Java도 Kotlin으로 개선되었습니다. Dart 언어는 JavaScript 언어와 비슷하기 때문에 Dart 언어에 익숙해지면 JavaScript 언어에도 익숙해질 수 있습니다. 언어의 특징들이 변화하고 있는 것입니다. 어느 것이 더 좋고 나쁜 지를 보여주는 내용은 아닙니다.

# Cloud Firestore
- 싱크를 맞추는 것은 개발자들에게 어려운 일이었습니다.
- 이제 1억명이 접속해도 문제 없는 애플리케이션을 혼자서도 개발할 수 있게 되었습니다.
- 이제 클라우드에서 싱크를 맞춰주기 때문에 휴대폰에서 메모장에 작성하더라도 컴퓨터에서 이어서 작성할 수 있습니다.
- Clound Firebase는 싱크 문제를 해결해줍니다. 오프라인 모드에서의 작업도 지원합니다. 트리 구조에서 정사각형 한 개는 Document, 정사각형 세 개가 모인 것은 Collection이라 합니다. 이 트리 구조 그림을 기억하기 바랍니다.
- 카카오톡은 새로고침할 필요 없이 상대가 메시지를 보내면 화면에 메시지가 왔다는 것이 갱신됩니다. 이를 push notification이라 하는 이유는 메시지를 push하여 데이터베이스에 새로운 데이터가 생기면 이를 구독하는 모든 사용자들에게 알려주기 때문입니다. Cloud Firebase는 이러한 기능을 제공합니다.
- Cloud Firebase는 여러 데이터센터에 사본을 저장하고 있기 때문에 자연재해로 인해 데이터센터 한 곳에서 화재가 발생하더라도 다른 데이터센터에 백업이 있으므로 데이터가 손실되지 않습니다. 그리고 더 가까운 데이터센터에서 데이터를 가져올 수 있습니다. 이를 직접 구현하는 것은 매우 어려운 일이지만 Cloud Firebase에서 이미 구현한 것입니다. Cloud Firebase의 의도는 이러한 기능을 개발하는데 시간 쓰지 말고 더 생산적인 곳에 시간을 쓰라는 것입니다.
- 개발자가 규칙을 정하면 데이터를 철저하게 봉쇄해주기 때문에 보안이 엄격한 애플리케이션도 쉽게 개발할 수 있습니다.

## Get started
- 데이터베이스에 데이터를 추가할 때 collection, document, collection(sub-collection), document, ... 순서로 추가합니다.
- 데이터베이스에 데이터를 추가할 때 얼마나 걸릴 지 알 수 없으므로 then을 사용하여 데이터 추가가 완료되면 사용자에게 메시지를 프린트합니다.
- 데이터베이스로부터 데이터를 가져올 때는 get을 사용합니다. 시간이 얼마나 걸릴지 알 수 없으므로 then을 사용합니다. users 안에 여러 명의 user들이 있을 수 있으므로 반복문을 사용합니다.
- 로그인을 했을 때만 read, write를 허용해주는 코드입니다. 이전에는 개발자가 모든 위험 요소를 직접 방어해야 했는데 이제는 Rules를 세움으로 방어할 수 있습니다.

## Data model
- 같은 collection 안에서 각 document의 이름은 고유해야 합니다.
- alovelace라는 document에 3개의 데이터가 map 형식으로 저장되어 있습니다.
- map 안에 map을 넣을 수 있습니다. value 자리에 map이 들어가 있습니다.
- collection을 통째로 가져올 수도 있습니다.
- collection 안에 collection을 바로 넣는 것이 아니라, collection 안에 document를 넣고 그 안에 collection을 넣는 방식으로 데이터를 저장합니다.

## Data types
- 웬만한 타입은 모두 데이터에 들어갈 수 있습니다.

## Database locations
- Uptime은 서버가 다운되지 않고 정상적으로 작동하는 시간입니다. Multi region을 적용함으로 안전성을 높였습니다.

## Structure data
- document에 데이터를 몰아 넣는 것보다는 Root-level collections를 권장합니다.
- users를 rooms 안에 넣거나 rooms를 users 안에 넣지 않고 둘 다 root에 둡니다. 이는 관계형 데이터베이스와도 비슷한 구조입니다. 테이블 안에 테이블을 넣지 않기 때문입니다.

## Add data
- add 대신 set을 사용할 수도 있습니다. set은 LA라는 이름을 직접 설정하고 싶을 때 사용합니다. 단 이 LA라는 이름이 고유함을 보장해야 합니다. 보장하기 어려운 경우 add를 사용하면 자동으로 고유한 이름을 만들어줍니다.
- Server Timestamp는 중요한 내용으로 기말고사에 나올 수 있습니다. 클라이언트의 타임스탬프를 기준으로 하면 클라이언트가 시스템 시간을 변경함에 따라 의도치 않은 조작이 발생할 수 있습니다. 따라서 서버의 타임스탬프를 기준으로 해야 합니다.
- Increment a numeric value는 데이터베이스 수업 때 배운 트랜잭션의 개념으로 중요합니다. increment 메소드를 사용하면 트랜잭션을 사용하지 않더라도 충돌하지 않음을 보장합니다.

## Delete data
- delete() 메소드만 사용하면 데이터를 삭제할 수 있습니다.

## Get data
- get()은 내가 가져오라고 할 때만 가져오는 것입니다. 일회성입니다.

## Get real-time updates
- snapshots().listen을 사용하여 특정한 찰나의 데이터들을 수집한 다음 변화가 발생할 때마다 사용자에게 알려줄 수 있습니다. 카카오톡을 생각하면 됩니다. 일회성이 아닙니다.

## Perform simple and compound queries
- where는 조건입니다.
- where 안에 다양한 조건을 설정할 수 있습니다.

## Order and limit data
- 데이터를 정렬하거나 몇 개만 보이게끔 설정할 수 있습니다.

## Get Started with Firebase Authentication on Flutter
- .authStateChanges().listen는 로그인, 로그아웃을 감지합니다. user == null이면 로그아웃을 한 것입니다.

## Manage Users in Firebase
- createUserWithEmailAndPassword()를 사용하면 이메일, 패스워드를 가지고 회원가입하는 것입니다.
- FirebaseAuth.instance.currentUser != null는 유저가 로그인 상태라는 것입니다.
- Get a user's provider-specific profile information는 유저가 제공하는 정보를 가져오는 것입니다.
- await user?.sendEmailVerification();는 이메일 인증입니다.

## Authenticate with Firebase Anonymously
- 아마존에 있는 익명 인증 기능입니다. 로그인 하지 않아도 장바구니가 활성화 되어 있습니다. 로그인을 하면 인증된 익명의 장바구니가 이전됩니다.

## Federated identity & social sign-in
- 안드로이드 환경에서는 generate the key를 별도로 수행해야 한다는 것만 기억하세요.

# Firebase Authentication
- 소셜 로그인 기능을 제공합니다.
- 로그인, 회원가입에 사용되는 인터페이스도 모두 제공합니다.
- 소셜 로그인 시 아이디가 중복되는 것을 검사해줍니다.

# Cloud Storage for Firebase
- 텍스트는 데이터베이스에 저장하고, 이미지는 스토리지에 저장합니다.
- 개인적인 사진을 자신 이외의 사용자들에게 공유되는 것을 막아줍니다.
- 업로드는 내 컴퓨터에 있는 것을 클라우드에 복사하는 것이고, 다운로드는 클라우드에 있는 것을 내 컴퓨터에 복사하는 것입니다.
- 업로드 또는 다운로드 중 네트워크가 불안정해지더라도 초기화된 후 처음부터 시작하는 것이 아니라 일시정지 했다가 재개합니다.
- 충분히 큰 용량을 제공합니다.

# Cloud Firestore Data model
- 데이터베이스는 data, document, collection으로 구성되어 있습니다.
- data는 document에 저장됩니다. collection은 document를 모아놓은 세트입니다.
- db.collection("users")와 같이 사용하여 collection을 통째로 가져올 수 있습니다.
- document 안에 collection이 들어갈 수 있습니다. 이를 subcollection이라 합니다.
- rooms라는 여러 개의 채팅방, roomA라는 하나의 채팅방, messages라는 전체 메시지, message1이라는 각각의 메시지, 이외에도 messages 아래에 message1 아래에 읽었는지 여부를 판단하는 subcollection 등을 추가할 수도 있습니다. 이 구조에 대한 이해가 있으면 불러오는 것은 쉽습니다.

# Cloud Firestore Data types
- 데이터베이스에 여러 종류의 데이터 타입으로 넣을 수 있습니다.
- 규칙만 제공해줄 뿐 개발자에게 다양한 선택지를 준 것입니다.

# FlutterFire
- 구글에서 공식적으로 제공하는 플러그인이기 때문에 안정적입니다.
- 여기서 필요한 기능들을 모두 사용할 수 있습니다. 프로젝트에 얼마든지 사용할 수 있습니다. 이를 사용할 때 함수 호출하듯이 간편하게 사용할 수 있습니다.
- 로그아웃 기능을 구현할 때 FirebaseAuth.instance.signOut()를 사용하면 간편하게 구현할 수 있습니다.
- await은 비동기식 코드에 사용되는 것입니다. 즉, 얼마나 기다려야 하는지를 알지 못하고 신호가 올 때까지 무기한으로 기다리는 경우에 사용하는 것입니다. 사용자가 언제 로그아웃할 지 모르므로 await을 사용하는 것입니다. then을 사용하는 이전 방식의 경우 callback hell에 빠질 수 있지만, await을 사용하면 이런 위험이 없습니다. 클라우드와 소통하는 대부분의 기능은 await을 사용합니다. 대부분의 기능들이 비동기식이기 때문입니다.
