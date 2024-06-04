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

## Firebase UI for Auth (Package of the Week)
- https://www.youtube.com/watch?v=jtFaMv2vGF0
- Flutter 공식 유튜브 채널 영상입니다.
- OAuth를 직접 구현하는 것은 번거로운 일입니다. Firebase에서는 몇 줄의 코드로 OAuth를 구현할 수 있습니다.
- HomeScreen은 개발자가 만든 페이지이고, SignInScreen은 내장되어 있는 페이지입니다. 로그인에 필요한 모든 기능이 구현되어 있는 페이지입니다.
- SignInScreen의 property 중 providers는 인증 방법에 대한 것입니다. 이메일 인증, 구글 인증, 깃헙 인증, 애플 인증, 트위터 인증 등을 추가하기만 하면 됩니다.
- 개발자가 자신의 앱에 구글 인증을 추가하기 위해서는 고유한 GoogleProvider를 제공해야 합니다. 따라서 구글로부터 clientId를 발급 받아 이를 전달해주어야 합니다.
- 구글에서 제공해주는 페이지에 대해 기본적인 커스터마이징이 가능합니다.
- 새로운 소셜 로그인이 생기면 Firebase에서도 업데이트할 것이므로 간편하게 사용할 수 있습니다. OAuth를 전문적으로 개발하는 개발 팀이 따로 있는 셈입니다. 이것이 생태계가 잘 갖추어진 프레임워크를 선택해야 하는 이유입니다.

## firebase_ui_auth
- https://pub.dev/packages/firebase_ui_auth
- firebase_ui_auth 패키지는 pub.dev에서 검색할 수 있습니다.
- initialRoute는 앱 사용자에게 처음으로 보여지는 페이지입니다. currentUser가 null이라는 것은 로그인 하지 않았다는 의미이므로 null이면 sign-in 페이지를 보여주고 null이 아니면 profile 페이지를 보여줍니다.
- SignInScreen, ProfileScreen 모두 이미 내장되어 있는 페이지들입니다.
- AuthStateChangeAction<SignedIn>이 발생하면, 즉 로그인을 하면 profile 페이지로 이동합니다.
- SignedOutAction이 발생하면, 즉 로그아웃을 하면 sign-in 페이지로 이동합니다.
- 위 방법은 첫 번째 방법입니다. 아래에서 두 번째 방법을 소개합니다.

# FirebaseUI를 사용하여 Flutter 앱에 사용자 인증 흐름 추가

## 1. 시작하기 전에
- https://firebase.google.com/codelabs/firebase-auth-in-flutter-apps?hl=ko#0

## 2. Firebase 프로젝트 생성 및 설정
- Template language에서 사용자에게 보여질 언어를 설정할 수 있고, 수정 버튼을 통해 사용자에게 보여질 문구도 설정할 수 있습니다.
- 지금까지는 클라우드를 생성하고 설정한 것이고, 이를 플러터 개발 환경과 연결해주어야 합니다. Firebase 프로젝트는 여러 개일 수 있기 때문에 개발 환경에서 어떤 Firebase 프로젝트를 사용할 것인지 지정해주어야 하는 것입니다.

## 3. Flutter 앱 설정
- Firebase 전용 명령어를 사용하기 위해 Firebase CLI를 설치합니다.
- flutterfire configure는 Flutter와 Firebase를 연결하는 부분을 설정하겠다는 것입니다.
- firebase_options.dart 파일이 자동으로 생성되고 clientId가 자동으로 발급됩니다.
```dart
WidgetsFlutterBinding.ensureInitialized();
await Firebase.initializeApp(
  options: DefaultFirebaseOptions.currentPlatform,
);
```
- main.dart 파일에는 원래 runApp(const MyApp()); 코드만 존재했는데, 위와 같은 코드가 추가되었습니다. Flutter 프레임워크가 완전히 부팅될 때까지 애플리케이션 위젯 코드 실행을 시작하지 않도록 Flutter에 지시하고, Firebase를 초기화하면서 현재 작업 중인 플랫폼을 식별하여 options property에게 전달합니다. 위에 Windows, MacOS 등 다양한 플랫폼 별로 데이터가 존재했기 때문에 이를 식별하여 해당하는 플랫폼의 데이터를 사용하는 것입니다.
- await을 사용하는 이유는 지구 반대편에 존재할 수 있는 Firebase를 초기화 할 때 시간이 얼마나 걸릴 지 알 수 없기 때문에 비동기식으로 구현하기 위함입니다.
- 위 코드는 변경할 일 없이 그대로 사용합니다.

## 4. 초기 FlutterFire UI 페이지 추가
- FutureBuilder, StreamBuilder가 있습니다. FutureBuilder는 일회성이고, StreamBuilder는 지속성입니다. 이 위젯들은 Firebase를 편리하게 사용하기 위한 위젯들입니다.
- authStateChanges는 로그인을 했거나, 로그아웃을 했을 때 전달됩니다. StreamBuilder는 stream이 변경될 때마다(사용자가 로그인 또는 로그아웃을 할 때마다) 이를 인식하여 builder 함수를 호출합니다. 이는 카카오톡 같은 채팅 앱에서도 유용하게 사용할 수 있는데, Collection 데이터가 변경될 때마다 builder 함수를 호출하게 할 수 있기 때문입니다.
- !snapshot.hasData는 순간 포착했을 때 데이터가 없다는 의미이므로 로그아웃 상태라는 것입니다. 따라서 SignInScreen을 보여줍니다. 로그인 상태라면 HomeScreen을 보여줍니다.
- 위 방법은 두 번째 방법입니다. 첫 번째 방법은 처음에 접속할 때만 initialScreen을 통해 로그인, 로그아웃에 대처가 되고 다음부터는 대처가 되지 않습니다. 그러나 두 번째 방법은 StreamBuilder가 계속해서 stream의 변경 여부를 듣고 있으므로 로그인, 로그아웃이 언제 얼마나 발생하든 대처가 됩니다. 따라서 두 번째 방법을 권장합니다.

## 5. 로그인 화면
- 기본적인 커스터마이징을 할 수 있습니다.
- headerBuilder, subtitleBuilder, footerBuilder, sideBuilder 등을 사용해 커스터마이징을 할 수 있습니다.
- 웹페이지에서는 좌우가 넓어지므로 레이아웃을 가로로 배치하고 싶을 수 있습니다. 이 때 sideBuilder를 사용할 수 있습니다.

## 6. 프로필 화면
- ProfileScreen은 이미 내장되어 있는 위젯입니다.
- 페이지의 각 버튼을 눌렀을 때 어디로 이동하게 할 지 커스터마이징할 수 있습니다.
- ProfileScreen 안에는 AppBar도 넣을 수 있고 children도 설정할 수 있어서 안에 Divider 등을 넣을 수 있습니다.

## 7. 멀티플랫폼 Google 인증 로그인
- 지금까지는 이메일 인증 방식만 했는데, 구글 인증 방식도 추가할 수 있습니다.
- GoogleProviderConfiguration()을 추가하면 됩니다.
- 웹에서도 구현하고 싶다면 웹을 위한 id를 복사해서 코드에 붙여 넣으면 됩니다.

# Flutter용 Firebase 알아보기

## 1. 시작하기 전에

## 2. 샘플 코드 가져오기
- widgets.dart 파일에는 내장된 위젯들을 사용하여 만든 새로운 위젯들이 선언되어 있습니다. 다른 언어에서 함수를 선언하는 것과 같습니다.
- authentication.dart 파일에는 버튼을 눌렀을 때 비로그인 상태이면 로그인 창을 보여주고 로그인 상태이면 로그아웃 창을 보여주는 코드, 버튼을 눌렀을 때 프로필 창을 보여주는 코드 등이 작성되어 있습니다.
- main.dart 파일에는 google_fonts.dart 패키지가 import 되어 있습니다. 이 패키지를 사용하여 구글에서 제공하는 각종 폰트들을 다이나믹하게 클라우드에서 가져올 수 있습니다. 앱에 직접 내장하는 것이 아니기 때문에 앱 용량을 절약할 수 있습니다.

## 3. Firebase 프로젝트 생성 및 구성
- Firestore는 데이터베이스입니다.
- 테스트 모드에서는 read, write를 항상 허락합니다. 단 아래의 조건을 만족하는 한에서만 작동하므로 timestamp.date의 날짜를 설정해야 합니다.
- Cloud Firestore location은 default로 해도 됩니다.

## 4. Firebase 구성
- macOS 구성은 macOS에서 동작하는 애플리케이션을 개발할 경우에만 해당합니다. 필요한 경우에만 하면 됩니다.

## 5. RSVP 기능 추가
- RSVP는 초대를 받은 1명 이상의 사람으로부터 응답을 받는 과정을 말합니다.
- Provider를 사용하기 위해서는 아래 3가지 개념을 알아야 합니다.
- ChangeNotifier: CART라는 state, 중요한 데이터를 가지고 있고, 이 데이터를 관리할 수 있는 메소드들도 가지고 있습니다.
- ChangeNotifierProvider: CART라는 state를 두는 곳
- Consumer: CART라는 state의 변화를 감지하고 다시 그리는 곳
- add(), removeAll(): 위로 올라가는 화살표
- notifyListeners(): 아래로 내려가는 화살표(Listener들아, Consumer들아, Subscriber들아, CART라는 state에 변화를 주었다는 걸 알리노니 들어라!)

### lib/app_state.dart 코드 리뷰
```dart
import 'package:firebase_auth/firebase_auth.dart'
    hide EmailAuthProvider, PhoneAuthProvider;
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_ui_auth/firebase_ui_auth.dart';
import 'package:flutter/material.dart';

import 'firebase_options.dart';

class ApplicationState extends ChangeNotifier { // 관리할 상태 데이터와 이 데이터를 관리할 수 있는 메소드들을 가지고 있는 ChangeNotifier입니다.
  ApplicationState() {
    init(); // 이 위젯이 실행될 때마다 초기화를 수행합니다.
  }

  bool _loggedIn = false; // 관리할 상태 데이터입니다. 로그인 여부에 대한 것입니다.
  bool get loggedIn => _loggedIn;

  Future<void> init() async {
    await Firebase.initializeApp(
        options: DefaultFirebaseOptions.currentPlatform); // 이를 통해 Flutter와 Firebase를 연동할 수 있습니다. 현재 사용 중인 플랫폼을 식별한 후 가져옵니다.

    FirebaseUIAuth.configureProviders([
      EmailAuthProvider(), // 현재 이메일 로그인만 포함된 상태입니다.
    ]);

    FirebaseAuth.instance.userChanges().listen((user) { // 로그인 했는지 로그아웃 했는지 감지하는 stream입니다. 일회성이 아니라 listen을 통해 계속해서 듣고 있습니다. 따라서 사용자가 로그인 또는 로그아웃 할 때마다 호출됩니다. 호출되면 상태 데이터를 변경하고 상태 데이터가 변경되었다는 것을 모두에게 알려줍니다. 이는 StreamBuilder를 사용하지 않은 버전입니다.
      if (user != null) {
        _loggedIn = true;
      } else {
        _loggedIn = false;
      }
      notifyListeners();
    });
  }
}

<lib/main.dart 코드 리뷰>
import 'package:firebase_ui_auth/firebase_ui_auth.dart'; // new
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';               // new, 패키지 이름에서도 알 수 있듯 네비게이션에 도움을 주는 패키지입니다.
import 'package:google_fonts/google_fonts.dart';
import 'package:provider/provider.dart';                 // new

import 'app_state.dart';                                 // new
import 'home_page.dart';

void main() {
  // Modify from here...
  WidgetsFlutterBinding.ensureInitialized(); // Firebase를 사용하기 전에 초기화 하지 않으면 오류가 발생할 수 있기 때문에 이를 점검합니다.

  runApp(ChangeNotifierProvider( // ChangeNotifierProvider를 최상단에 둠으로 어느 곳에서든 consumer를 만들어 상태에 접근할 수 있게 합니다.
    create: (context) => ApplicationState(),
    builder: ((context, child) => const App()),
  ));
  // ...to here.
}

// Add GoRouter configuration outside the App class
final _router = GoRouter(
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const HomePage(),
      routes: [
        GoRoute(
          path: 'sign-in', // GoRoute 안에 GoRoute를 사용할 수 있습니다. 즉 이는 /sign-in인 경우를 의미합니다.
          builder: (context, state) {
            return SignInScreen( // 내장된 위젯입니다.
              actions: [
                ForgotPasswordAction(((context, email) {
                  final uri = Uri(
                    path: '/sign-in/forgot-password', // 내장된 위젯이라 하더라도 어디로 이동할지에 대한 것은 커스터마이징할 수 있습니다.
                    queryParameters: <String, String?>{
                      'email': email,
                    },
                  );
                  context.push(uri.toString());
                })),
                AuthStateChangeAction(((context, state) {
                  if (state is SignedIn || state is UserCreated) {
                    var user = (state is SignedIn)
                        ? state.user
                        : (state as UserCreated).credential.user;
                    if (user == null) {
                      return;
                    }
                    if (state is UserCreated) { // 계정을 생성한 상태라면 유저의 프로필 이름을 이메일 주소의 @ 앞의 문자열로 설정합니다. 기말고사에 안 나옵니다.
                      user.updateDisplayName(user.email!.split('@')[0]);
                    }
                    if (!user.emailVerified) { // 이메일 인증을 해야 가입할 수 있는 시스템입니다. 유저가 이메일 인증을 하지 않은 상태라면 인증용 이메일을 보내줍니다. 기말고사에 안 나옵니다.
                      user.sendEmailVerification();
                      const snackBar = SnackBar(
                          content: Text(
                              'Please check your email to verify your email address'));
                      ScaffoldMessenger.of(context).showSnackBar(snackBar);
                    }
                    context.pushReplacement('/'); // 이메일 인증을 했다면 /로 네비게이트합니다.
                  }
                })),
              ],
            );
          },
          routes: [
            GoRoute(
              path: 'forgot-password',
              builder: (context, state) {
                final arguments = state.queryParams;
                return ForgotPasswordScreen( // 내장된 위젯입니다.
                  email: arguments['email'],
                  headerMaxExtent: 200,
                );
              },
            ),
          ],
        ),
        GoRoute(
          path: 'profile',
          builder: (context, state) {
            return ProfileScreen( // 내장된 위젯입니다.
              providers: const [],
              actions: [
                SignedOutAction((context) {
                  context.pushReplacement('/');
                }),
              ],
            );
          },
        ),
      ],
    ),
  ],
);
// end of GoRouter configuration

// Change MaterialApp to MaterialApp.router and add the routerConfig
class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'Firebase Meetup',
      theme: ThemeData(
        buttonTheme: Theme.of(context).buttonTheme.copyWith(
              highlightColor: Colors.deepPurple,
            ),
        primarySwatch: Colors.deepPurple,
        textTheme: GoogleFonts.robotoTextTheme(
          Theme.of(context).textTheme,
        ),
        visualDensity: VisualDensity.adaptivePlatformDensity,
        useMaterial3: true,
      ),
      routerConfig: _router, // new, 위에서 선언한 GoRouter를 routerConfig에 전달함으로 동작하게 됩니다.
    );
  }
}
```
### go_router package
- https://pub.dev/documentation/go_router/latest/topics/Configuration-topic.html
- 네비게이션에 도움을 주는 패키지입니다.
- 예를 들어, 각 학번에 해당하는 개인정보 페이지를 만들어야 한다고 가정합니다. 그러면 5000명의 학생이 있는 경우 5000개의 페이지에 대한 경로를 하드 코딩해야 합니다. 그러나 이 패키지를 사용하면 :userId와 같이 앞에 :를 붙여 변수처럼 사용할 수 있고, 이를 사용하여 5000명이 되든 50000명이 되든 UserScreen 생성자에 userId 변수를 전달하여 각 학번에 해당하는 개인정보 페이지에 대한 경로를 간결하게 코딩할 수 있습니다.
- query string을 통해 전달되는 데이터를 사용할 수 있습니다.

### lib/home_page.dart 코드 리뷰
```dart
import 'package:firebase_auth/firebase_auth.dart' // new
    hide EmailAuthProvider, PhoneAuthProvider;    // new
import 'package:flutter/material.dart';           // new
import 'package:provider/provider.dart';          // new

import 'app_state.dart';                          // new
import 'src/authentication.dart';                 // new
import 'src/widgets.dart';

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Firebase Meetup'),
      ),
      body: ListView(
        children: <Widget>[
          Image.asset('assets/codelab.png'),
          const SizedBox(height: 8),
          const IconAndDetail(Icons.calendar_today, 'October 30'),
          const IconAndDetail(Icons.location_city, 'San Francisco'),
          // Add from here
          Consumer<ApplicationState>( // Consumer는 상태 변화가 발생했다는 알림(ChangeNotifier)이 발생할 때마다 호출됩니다. 따라서 로그인 또는 로그아웃을 할 때마다 호출됩니다. 사용자가 로그인 또는 로그아웃을 할 때마다 Consumer의 builder 함수가 호출되고 화면을 새로 그려주게 됩니다. 이 때 AuthFunc 위젯도 새로 그려지므로 이 위젯 안에서 로그인 시 출력하고자 하는 것, 로그아웃 시 출력하고자 하는 것들이 화면을 새로 그리면서 모두 반영됩니다.
            builder: (context, appState, _) => AuthFunc(
                loggedIn: appState.loggedIn,
                signOut: () {
                  FirebaseAuth.instance.signOut();
                }),
          ),
          // to here
          const Divider(
            height: 8,
            thickness: 1,
            indent: 8,
            endIndent: 8,
            color: Colors.grey,
          ),
          const Header("What we'll be doing"),
          const Paragraph(
            'Join us for a day full of Firebase Workshops and Pizza!',
          ),
        ],
      ),
    );
  }
}
```
## 6. Firestore에 메시지 쓰기

### lib/guest_book.dart 코드 리뷰
```dart
import 'dart:async';

import 'package:flutter/material.dart';

import 'src/widgets.dart';

class GuestBook extends StatefulWidget {
  const GuestBook({required this.addMessage, super.key});

  final FutureOr<void> Function(String message) addMessage; // 함수를 파라미터로 전달 받은 것입니다.

  @override
  State<GuestBook> createState() => _GuestBookState();
}

class _GuestBookState extends State<GuestBook> {
  final _formKey = GlobalKey<FormState>(debugLabel: '_GuestBookState');
  final _controller = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(8.0),
      child: Form(
        key: _formKey,
        child: Row(
          children: [
            Expanded(
              child: TextFormField(
                controller: _controller,
                decoration: const InputDecoration(
                  hintText: 'Leave a message',
                ),
                validator: (value) {
                  if (value == null || value.isEmpty) {
                    return 'Enter your message to continue';
                  }
                  return null;
                },
              ),
            ),
            const SizedBox(width: 8),
            StyledButton(
              onPressed: () async {
                if (_formKey.currentState!.validate()) { // 이 부분이 중요합니다. SEND 버튼을 누르면 이 조건문이 실행되는데, 유효성 검사를 통과하면 텍스트 컨트롤러에 사용자가 작성한 텍스트가 서버에 전송됩니다. 서버에서 언제 연락이 올 지 모르기 때문에 await을 사용해 비동기식으로 작성했습니다. 그리고 텍스트가 서버에 잘 전송이 되었다는 연락을 받으면 텍스트 컨트롤러는 비워줍니다. 여기서 widget은 Flutter 팀에서 만든 문법인데, 이 코드에서는 이 코드가 포함된 GuestBook 위젯을 지칭합니다. addMessage 위젯이 GuestBook 위젯 안에 호출되어 있기 때문에, 이를 참조하기 위해서는 widget을 사용해 GuestBook에 접근해야 하는 것입니다.
                  await widget.addMessage(_controller.text);
                  _controller.clear();
                }
              },
              child: Row(
                children: const [
                  Icon(Icons.send),
                  SizedBox(width: 4),
                  Text('SEND'),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```
### lib/app_state.dart 코드 리뷰
```dart
import 'package:cloud_firestore/cloud_firestore.dart'; // new
import 'package:firebase_auth/firebase_auth.dart'
    hide EmailAuthProvider, PhoneAuthProvider;
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_ui_auth/firebase_ui_auth.dart';
import 'package:flutter/material.dart';

import 'firebase_options.dart';

class ApplicationState extends ChangeNotifier {

  // Current content of ApplicationState elided ...

  // Add from here...
  Future<DocumentReference> addMessageToGuestBook(String message) { // 사용자가 입력한 메시지를 화면의 GuestBook 위치에 표시해주는 함수입니다.
    if (!_loggedIn) {
      throw Exception('Must be logged in'); // 비로그인 상태이면 GuestBook에 글을 작성할 수 없으므로 예외를 출력합니다.
    }

    return FirebaseFirestore.instance // Firebase에 데이터를 저장합니다.
        .collection('guestbook') // guestbook이라는 이름의 컬렉션에 데이터를 추가합니다.
        .add(<String, dynamic>{
      'text': message,
      'timestamp': DateTime.now().millisecondsSinceEpoch,
      'name': FirebaseAuth.instance.currentUser!.displayName,
      'userId': FirebaseAuth.instance.currentUser!.uid,
    });
  }
  // ...to here.
}
```
### lib/home_page.dart 코드 리뷰
```dart
import 'package:firebase_auth/firebase_auth.dart'
    hide EmailAuthProvider, PhoneAuthProvider;
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

import 'app_state.dart';
import 'guest_book.dart';                         // new
import 'src/authentication.dart';
import 'src/widgets.dart';

class HomePage extends StatelessWidget {
  const HomePage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Firebase Meetup'),
      ),
      body: ListView(
        children: <Widget>[
          Image.asset('assets/codelab.png'),
          const SizedBox(height: 8),
          const IconAndDetail(Icons.calendar_today, 'October 30'),
          const IconAndDetail(Icons.location_city, 'San Francisco'),
          Consumer<ApplicationState>(
            builder: (context, appState, _) => AuthFunc(
                loggedIn: appState.loggedIn,
                signOut: () {
                  FirebaseAuth.instance.signOut();
                }),
          ),
          const Divider(
            height: 8,
            thickness: 1,
            indent: 8,
            endIndent: 8,
            color: Colors.grey,
          ),
          const Header("What we'll be doing"),
          const Paragraph(
            'Join us for a day full of Firebase Workshops and Pizza!',
          ),
          // Modify from here...
          Consumer<ApplicationState>(
            builder: (context, appState, _) => Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                if (appState.loggedIn) ...[ // ...은 spread operator입니다.
                  const Header('Discussion'),
                  GuestBook( // GuestBook이 Consumer로 래핑되어 있습니다. 현재 이 앱에서는 로그인 여부에 대한 상태만 관리하고 있습니다. 따라서 사용자가 로그인 또는 로그아웃을 하게 되면 알림을 통해 Consumer의 builder 함수가 호출되고, Column부터 시작하는 화면의 영역을 새로 그려줍니다. 이 때 if문을 통과해야 하는데, 로그인 상태에서만 메시지를 추가해줍니다. 조건문이 children 안에 포함되어 훨씬 읽기 수월하다는 것을 알 수 있습니다.
                    addMessage: (message) =>
                        appState.addMessageToGuestBook(message),
                  ),
                ],
              ],
            ),
          ),
          // ...to here.
        ],
      ),
    );
  }
}
```
## 7. 메시지 읽기
- lib/guest_book_message.dart 파일은 메시지를 오브젝트화 하기 위해 생성한 파일입니다. 여기서 GuestBookMessage는 위젯이 아닌 함수입니다. extends를 하지 않기 때문입니다. Classwork를 하기 위해서는 name, message 외에도 2개의 변수가 추가로 사용되어야 합니다.

### lib/app_state.dart
```dart
  bool _loggedIn = false;
  bool get loggedIn => _loggedIn;

  // Add from here...
  StreamSubscription<QuerySnapshot>? _guestBookSubscription;
  List<GuestBookMessage> _guestBookMessages = [];
  List<GuestBookMessage> get guestBookMessages => _guestBookMessages;
  // ...to here.
```
- 사용자가 방명록에 남기는 모든 글 목록을 list 형태로 저장한 상태를 추가했습니다. 원래는 로그인 여부 상태만 있었는데, 방명록 상태가 추가된 것입니다.
```dart
  Future<void> init() async {
    await Firebase.initializeApp(
        options: DefaultFirebaseOptions.currentPlatform);

    FirebaseUIAuth.configureProviders([
      EmailAuthProvider(),
    ]);
    
    FirebaseAuth.instance.userChanges().listen((user) {
      if (user != null) {
        _loggedIn = true; // 기존에는 로그인 상태만 존재했습니다. 그러나 위에서 새로운 상태를 추가함에 따라 아래의 코드가 추가되었습니다.
        _guestBookSubscription = FirebaseFirestore.instance
            .collection('guestbook')
            .orderBy('timestamp', descending: true) // 최신순으로 정렬하는 것입니다.
            .snapshots() // 방명록에 변화가 발생할 때마다 스냅샷으로 남기는 것입니다.
            .listen((snapshot) { // 스냅샷이 발생하는 것을 계속해서 듣고 있습니다. 이는 future가 아닌 stream입니다. 방명록에 변화가 발생하게 되면 이를 감지하는 것입니다. 그리고 100명이 이 앱을 사용하는 경우 1명이 방명록에 글을 남기면 다른 99명도 방명록이 새로 그려집니다. 따라서 이는 카카오톡의 채팅 기능과도 일맥상통하는 기능을 구현하는 것입니다.
          _guestBookMessages = []; // 방명록에 변화가 발생하면 우선 이 상태를 빈 list로 초기화한 후 아래의 반복문을 돌립니다.
          for (final document in snapshot.docs) { // 데이터베이스에 저장된 모든 데이터를 받아와서 각각의 document에 저장된 name, text 등의 데이터를 GuestBookMessage로 오브젝트화 하여 방명록 상태에 추가하는 반복문입니다.
            _guestBookMessages.add(
              GuestBookMessage(
                name: document.data()['name'] as String,
                message: document.data()['text'] as String, // Classwork를 하기 위해서는 여기에 추가로 2개의 데이터가 더 필요할 것입니다.
              ),
            );
          }
          notifyListeners(); // 방명록이 업데이트 되었으므로 이를 Consumer들에게 알립니다. 그러면 Consumer들은 화면을 새로 그려줍니다.
        });
      } else {
        _loggedIn = false;
        _guestBookMessages = [];
        _guestBookSubscription?.cancel();
      }
      notifyListeners();
    });
  }
```
### lib/guest_book.dart 코드 리뷰
```dart
class GuestBook extends StatefulWidget {
  // Modify the following line:
  const GuestBook({
    super.key, 
    required this.addMessage, 
    required this.messages, // messages라는 것이 새롭게 추가되었습니다.
  });

  final FutureOr<void> Function(String message) addMessage;
  final List<GuestBookMessage> messages; // new

  @override
  _GuestBookState createState() => _GuestBookState();
}

class _GuestBookState extends State<GuestBook> {
  final _formKey = GlobalKey<FormState>(debugLabel: '_GuestBookState');
  final _controller = TextEditingController();

  @override
  // Modify from here...
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        // ...to here.
        Padding(
          padding: const EdgeInsets.all(8.0),
          child: Form(
            key: _formKey,
            child: Row(
              children: [
                Expanded(
                  child: TextFormField(
                    controller: _controller,
                    decoration: const InputDecoration(
                      hintText: 'Leave a message',
                    ),
                    validator: (value) {
                      if (value == null || value.isEmpty) {
                        return 'Enter your message to continue';
                      }
                      return null;
                    },
                  ),
                ),
                const SizedBox(width: 8),
                StyledButton(
                  onPressed: () async {
                    if (_formKey.currentState!.validate()) {
                      await widget.addMessage(_controller.text);
                      _controller.clear();
                    }
                  },
                  child: Row(
                    children: const [
                      Icon(Icons.send),
                      SizedBox(width: 4),
                      Text('SEND'),
                    ],
                  ),
                ),
              ],
            ),
          ),
        ),
        // Modify from here...
        const SizedBox(height: 8),
        for (var message in widget.messages)
          Paragraph('${message.name}: ${message.message}'), // Classwork를 하기 위해서는 timestamp도 추가되어야 합니다. 위에서는 방명록에 작성한 데이터를 오브젝트로 변환하여 list에 넣은 것이고, 여기서는 그 list를 사용하여 화면에 나타낼 형태로 변환한 것입니다. 충 2번의 변환을 한 것입니다.
        const SizedBox(height: 8),
      ],
      // ...to here.
    );
  }
}
```
## 8. 기본 보안 규칙 설정
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /guestbook/{entry} {
      allow read: if request.auth.uid != null; // guestbook의 모든 데이터는 사용자가 로그인 상태일 때만 읽는 것을 허락합니다.
      allow write:
        if request.auth.uid == request.resource.data.userId; // guestbook의 모든 데이터는 작성된 글의 id와 현재 로그인된 사용자의 id가 동일할 때만 수정할 수 있습니다. 즉 자신이 작성한 글만 수정할 수 있습니다.
    }
  }
}
```
## 9. 보너스 단계: 배운 내용을 연습하세요
- 화면에서 YES, NO 부분은 아직까지 작성되지 않았습니다. 이를 제작하는 보너스 단계입니다.

# Cloud Storage for Firebase
- 텍스트는 데이터베이스에 저장하고, 이미지는 스토리지에 저장합니다.
- 개인적인 사진을 자신 이외의 사용자들에게 공유되는 것을 막아줍니다.
- 업로드는 내 컴퓨터에 있는 것을 클라우드에 복사하는 것이고, 다운로드는 클라우드에 있는 것을 내 컴퓨터에 복사하는 것입니다.
- 업로드 또는 다운로드 중 네트워크가 불안정해지더라도 초기화된 후 처음부터 시작하는 것이 아니라 일시정지 했다가 재개합니다.
- 충분히 큰 용량을 제공합니다.

## Flutter에서 Cloud Storage 시작하기
- Storage를 이해하는 좋은 방법으로는 구글 드라이브를 생각하면 됩니다. 파일을 업로드 및 다운로드할 수 있고, 파일을 볼 수 있고, 파일의 링크를 공유할 수 있습니다.

### Cloud Storage 설정
```dart
final storage = FirebaseStorage.instance;
```
- 클라우드 서비스를 사용하는 방법은 모두 동일합니다. 클라우드 서비스 중 사용하고자 하는 특정 서비스의 인스턴스를 가져오면 됩니다. 위 코드에서는 지구 반대편에 있을 수도 있는 클라우드 서비스 중 FirebaseStorage 서비스의 인스턴스를 가져왔습니다.

## Flutter에서 Cloud Storage 참조 만들기

### 참조 만들기
- 구글 드라이브에 접속하면 내 저장소에 루트라는 개념이 존재하고 하위 폴더도 존재합니다. 대부분의 경우, 처음 접속하면 뜨는 위치가 루트입니다.
- 기본적으로 폴더 또는 파일을 제어하기 위해서는 폴더 또는 파일에 대한 참조를 만들어야 합니다. 이는 폴더 또는 파일을 가리키는 포인터의 개념입니다.

```dart
final storageRef = FirebaseStorage.instance.ref();
```
- 루트에 대한 참조를 만드는 코드입니다.

```dart
// Create a child reference
// imagesRef now points to "images"
final imagesRef = storageRef.child("images");

// Child references can also take paths
// spaceRef now points to "images/space.jpg
// imagesRef still points to "images"
final spaceRef = storageRef.child("images/space.jpg");
```
- "images"라는 하위 폴더에 대한 참조, "images/space.jpg"라는 하위 폴더 내 파일에 대한 참조를 만드는 코드입니다.
- 위 코드의 참조는 업로드를 할 때는 Destination이 될 것이고, 다운로드를 할 때는 Source가 될 것입니다. 왜냐하면 위 코드의 참조는 클라우드의 폴더 또는 파일을 가리키는 참조이기 때문입니다.
- 파일을 보기 좋게 관리하기 위해서는 폴더를 사용하는 것이 좋습니다. 예를 들어, 호텔을 소개하는 이미지와 고객이 후기에 올리는 호텔 사진은 서로 다른 폴더에 구분해서 저장되게 하는 것이 좋습니다.
- 업로드, 다운로드는 모두 복사의 개념입니다. From, To 또는 Source, Destination을 정하는 점에서 말입니다. 업로드는 클라이언트(From 또는 Source)의 폴더 또는 파일을 서버(To, Destination)에 복사하는 것입니다. 다운로드는 서버(From 또는 Source)의 폴더 또는 파일을 클라이언트(To, Destination)에 복사하는 것입니다. 따라서 From, To 또는 Source, Destination을 잘 지정해주기만 하면 업로드, 다운로드는 원활하게 수행할 수 있습니다.

## Flutter에서 Cloud Storage로 파일 업로드

### 파일 업로드
```dart
// Create a storage reference from our app
final storageRef = FirebaseStorage.instance.ref();

// Create a reference to "mountains.jpg"
final mountainsRef = storageRef.child("mountains.jpg");

// Create a reference to 'images/mountains.jpg'
final mountainImagesRef = storageRef.child("images/mountains.jpg");

// While the file names are the same, the references point to different files
assert(mountainsRef.name == mountainImagesRef.name);
assert(mountainsRef.fullPath != mountainImagesRef.fullPath);
```
- 위 코드에서는 클라이언트의 이미지 파일을 "images" 폴더 안에 "mountains.jpg"라는 이름으로 업로드하기 위한 참조를 생성했습니다.

### 파일에서 업로드
```dart
Directory appDocDir = await getApplicationDocumentsDirectory();
String filePath = '${appDocDir.absolute}/file-to-upload.png';
File file = File(filePath);

try {
  await mountainsRef.putFile(file);
} on firebase_core.FirebaseException catch (e) {
  // ...
}
```
- 위 2줄의 코드를 사용할 일은 거의 없습니다. 왜냐하면 SNS를 사용할 때 이미지에 대한 경로를 직접 설정하여 이미지를 등록하는 것이 아니라, 처음부터 갤러리가 뜨고 이미지를 선택하여 등록하기 때문입니다. 위 2줄의 코드는 클라이언트의 경로를 설정하는 코드이므로 수업에서는 사용할 일이 없습니다.
- 클라이언트의 파일인 file(From, Source)을 위에서 생성한 참조인 mountainsRef(To, Destination)에 업로드합니다. 이 한 줄로 업로드를 수행할 수 있습니다.

```dart
final file = await ImagePicker().pickImage(source: ImageSource.gallery);
UploadTask? task = await uploadFile(file);
```
- 수업에서는 폴더 또는 파일에 대한 경로를 직접 설정할 필요 없이 image_picker라는 오픈소스 패키지를 사용합니다. 이렇게 하면 사용자에게 갤러리를 띄워주고 사용자가 선택한 이미지 파일을 file에 저장해줍니다. 사용자는 file을 전달함으로 업로드를 수행할 수 있습니다.

- <문자열에서 업로드>, <원시 데이터 업로드> 기능도 제공하지만 수업에서 사용하지는 않습니다. 문자열, 원시 데이터를 파일의 형태로 저장할 수 있습니다. 수업에서는 putFile()만 사용합니다.

### 다운로드 URL 가져오기
```dart
await mountainsRef.getDownloadURL();
```
- 중요한 기능입니다. SNS에서는 업로드한 이미지를 사용자에게 보여주어야 하기 때문입니다. 사용자에게 보여주기 위해서는 Image.network()를 사용해야 하고 이미지의 URL을 전달해주어야 합니다. 위 코드는 참조가 가리키는 클라우드의 폴더 또는 파일의 URL을 받아오는 코드입니다. 받아온 URL은 데이터베이스(Firestore)에 저장하는 것이 좋습니다. 왜냐하면 URL이 필요할 때마다 위 코드를 호출하게 되면 참조가 가리키는 클라우드를 탐색해야 하기 때문입니다. 처음 URL을 받아왔을 때 데이터베이스에 저장하게 되면, 이를 바로 사용할 수 있으므로 불필요한 클라우드 탐색을 줄일 수 있습니다. 데이터베이스에 저장하지 않고 매번 URL을 받아오기 위해 클라우드를 탐색하게 되면 버벅거림 현상이 발생할 수도 있습니다.
- 예를 들어, A 호텔의 이미지를 업로드하는 상황을 생각해봅시다. Firestore 데이터베이스에는 A 호텔에 대한 정보가 hotels라는 이름의 Collection에 Document로 저장되어 있을 것입니다. 이 Document에 A 호텔의 이미지의 URL을 저장하면 되는 것입니다.

### 파일 메타데이터 추가
- 구글 드라이브에 저장된 파일의 세부정보를 클릭하면 파일의 소유자, 파일에 대한 권한을 가진 사용자 등 파일에 대한 정보를 확인할 수 있습니다. 이를 파일 메타데이터라 합니다.

```dart
try {
  await mountainsRef.putFile(file, SettableMetadata(
    contentType: "image/jpeg",
  ));
} on firebase_core.FirebaseException catch (e) {
  // ...
}
```
- putFile()을 할 때 file 뿐만 아니라 파일의 contentType이 image/jpeg라는 메타데이터를 함께 Storage에 업로드할 수 있습니다. 불가피한 경우에는 이렇게 할 수도 있지만, 대부분의 경우 데이터베이스에 저장하는 것을 권장합니다.

### 업로드 관리
- 고용량의 파일을 업로드하는 경우 업로드를 일시정지, 재개, 취소할 수 있어야 합니다. 터널을 지나는 등 네트워크가 원활하지 않은 상황에서 진행되던 업로드를 일시정지하지 못해 매번 취소된다면 매우 불편하기 때문입니다.

### 업로드 진행률 모니터링
- 업로드 진행률 모니터링을 확인할 수 있고, 각 상태에 따라 적절한 동작을 지정해줄 수 있습니다.

## Flutter에서 Cloud Storage로 파일 다운로드

### 참조 만들기
- 업로드를 할 때는 참조가 Destination이었지만, 다운로드를 할 때는 참조가 Source입니다. 서버의 파일을 클라이언트로 복사하려는 것이기 때문입니다.

### 로컬 파일로 다운로드
```dart
final downloadTask = islandRef.writeToFile(file);
```
- Source(islandRef)를 Destination(file)에 write(다운로드)하는 코드입니다.

## Flutter에서 Cloud Storage로 파일 메타데이터 사용
- 저장한 파일 메타데이터를 getMetadata() 함수를 통해 확인하고, updateMetadata() 함수를 통해 업데이트할 수 있습니다.

## Flutter에서 Cloud Storage로 파일 삭제
- 삭제할 폴더 또는 파일에 대한 참조를 생성하여 delete() 함수를 호출하면 삭제할 수 있습니다.

## Flutter에서 Cloud Storage로 파일 나열
- listAll() 함수를 통해 파일 목록을 조회할 수 있습니다.

## Cloud Storage용 보안 규칙 언어의 핵심 구문 알아보기
- Storage에서도 Firestore에서처럼 Security Rule을 설정할 수 있습니다.

## firebase_storage 11.1.2
- https://pub.dev/packages/firebase_storage/example
- 오른쪽에 있는 Repository (GitHub) 링크에 있는 example 폴더를 통해 예제를 직접 경험함으로 패키지를 학습할 수도 있습니다.
- Comment를 형식에 맞게 작성하면 자동으로 Documentation으로 변환되게 할 수 있습니다.
- FutureBuilder는 일회성으로, StreamBuilder는 연속성으로 데이터를 읽습니다.
- future에서는 get() 함수를 사용합니다. stream에서는 snapshots() 함수를 사용합니다.
- isFutre 변수는 일회성으로 읽을지, 연속성으로 읽을지 정하는 변수입니다.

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
