# User interface

## Introduction to widgets
- 레고에서 각 레고 블록이 위젯이라 생각하면 됩니다.
- 텍스트, 아이콘, 버튼 등의 요소들도 위젯이고, 이 요소들이 모여 있는 페이지들도 위젯이고, 이 페이지들이 모여 있는 앱들도 위젯입니다.

## Hello world
- Text 위젯 안에 'Hello, world!' 스트링이 포함되어 있습니다.
- Text 위젯, Center 위젯 앞에는 new가 생략되어 있습니다. 이는 코드를 간결하게 만들기 위함입니다.
- textDirection은 Text 위젯의 네임드 파라미터, child는 Center 위젯의 네임드 파라미터입니다. 네임드 파라미터를 사용하지 않고 순서로만 전달하는 것도 가능합니다.
- 한국어, 영어는 왼쪽에서 오른쪽으로 쓰지만 히브리어는 오른쪽에서 왼쪽으로 씁니다. TextDirection은 이러한 텍스트의 방향을 지정하기 위한 것입니다. 이 한 줄의 코드를 통해 다국어를 고려하는 언어임을 알 수 있습니다.
- runApp을 사용해 플러터 프레임워크에게 화면에 표시하고자 하는 앱을 전달합니다.
- material 안에 각종 아이콘들이 내장되어 있습니다.

## Basic widgets
- 컴포넌트를 직접 그리는 코드입니다.

## Using Material Components
- 직접 그렸던 컴포넌트가 AppBar 위젯으로 내장되어 있으므로 이를 사용하게 되면 컴포넌트를 직접 그릴 필요 없이 간편하게 사용할 수 있습니다.

## Building layouts
- 앱의 레이아웃이 4개의 큰 요소로 구성되어 있습니다.

## Create the app base code
- 각종 아이콘들이 내장되어 있는 material을 import 합니다.
- main() 안에는 runApp 코드 한 줄만 있기 때문에 =>를 사용해 간결하게 작성합니다.
- MyApp 클래스는 StatelessWidget 클래스를 상속 받습니다. 이를 통해 state가 있는 위젯이 있고 없는 위젯이 있다는 것을 알 수 있습니다.
- MyApp 클래스의 생성자를 코드와 같은 문법으로 간결하게 작성할 수 있습니다.
- build 함수는 사용자가 호출하지 않고 플러터 프레임워크에서 자동으로 호출합니다.
- MaterialApp은 앱 레벨에서 전체 앱을 설정하는 위젯입니다. 이 코드에서는 title, home 네임드 파라미터를 전달하는데, home은 홈 페이지 즉 첫 페이지를 의미합니다. 입시 시즌의 학교 웹 사이트, 명절 시즌의 기차 웹 사이트는 기존의 페이지와 다른 페이지가 뜨는 것처럼 여러 개의 페이지로 구성되어 있을 수 있기 때문에 기본이 되는 홈 페이지를 설정하는 것입니다.
- Scaffold는 페이지 레벨에서 한 페이지의 레이아웃을 설정하는 위젯입니다. 이 코드에서는 appBar, body 네임드 파라미터를 전달하는데, appBar는 페이지 상단에 위치합니다.

## Add a drawer to a screen
- 서랍장을 여닫는 것처럼 동작하는 기능입니다. 햄버거 버튼을 클릭하면 열립니다.
- Scaffold는 건물을 지을 때 틀을 잡아주는 비계처럼 한 페이지의 레이아웃을 잡아줍니다.
- drawer는 Scaffold의 파라미터입니다.
- 앱을 만드는데 필요한 대부분의 것들은 위젯으로 구현되어 있거나 위젯을 응용해서 만들 수 있습니다.
- Column은 스크롤이 불가능하고 ListView는 스크롤이 가능합니다.
- 한 개일 때는 child, 두 개 이상일 때는 children을 사용합니다.
- 마우스로 누를 때는 click, 손가락으로 누를 때는 tap이라는 표현을 사용합니다.
- 손가락으로 누를 때 실행되는 callback 함수가 익명 함수로 작성되어 있습니다.
- 앱을 사용할 때 뒤로 가기를 누르면 직전의 페이지로 돌아가야 하기 때문에 스택 구조로 되어 있습니다.
- 높이, 슬라이드 인, 슬라이드 아웃 등의 애니메이션은 기본으로 설정되어 있습니다.
- 햄버거 버튼을 누르면 새로운 페이지가 push, Item 1 또는 Item 2 버튼을 누르면 현재 페이지가 pop이 되는 구조로 되어 있습니다.
- 앱을 만들 때 사용하는 각종 아이콘, 위젯 등이 내장된 material 패키지를 import 합니다. 이번 학기 동안에는 계속해서 import 할 것입니다.
- => 기호는 body가 한 줄일 때 한 줄을 위해 { } 처리를 해야 하는 번거로움을 덜기 위해 사용합니다.
- runApp은 플러터 프레임워크에게 위젯 트리의 조상을 알려줍니다. 가장 기본이 되는 아이콘, 버튼 등의 요소들도 위젯이고, 이러한 요소들이 모인 페이지도 위젯이고, 이러한 페이지들이 모인 앱도 위젯입니다. 이처럼 트리 구조로 되어 있는 앱의 조상을 runApp을 사용해 플러터 프레임워크에게 알려주면, 조상에서부터 시작해 아래로 내려가면서 모든 위젯들을 살핀 후 이를 화면에 그려줍니다.
- 위젯 트리의 조상이 되는 MyApp 위젯을 플러터 프레임워크에게 알려줍니다. MyApp 위젯은 StatelessWidget입니다. StatefulWidget, StatelessWidget으로 나누는 이유는 60 fps를 지향하기 때문입니다. 즉, 1초에 60번 다시 그려줄 수 있는 속도를 지향하는 것인데, 이렇게 하기 위해서는 플러터 프레임워크에게 갱신해야 하는 위젯, 갱신하지 않고 건너뛰어도 되는 위젯을 알려줄 필요가 있기 때문에 나누는 것입니다. 그러나 StatefulWidget이라고 해서 반드시 1초에 60번 다시 그릴 때마다 갱신해야 하는 것은 아닙니다. 텍스트 박스의 경우 값이 타이핑 될 때만, 체크 박스의 경우 체크가 될 때만 상태가 변하기 때문에 이를 setState() 함수를 사용해서 값이 변했을 때만 값이 변했다고 알려서 다음에 다시 그릴 때 갱신하게끔 할 수 있습니다.
- build 함수는 사용자가 호출할 일이 없습니다. 플러터 프레임워크에서 호출합니다.
- Scaffold는 페이지 레벨에서 한 페이지의 전체 레이아웃을 잡아주는 것이고, MaterialApp은 앱 레벨에서 앱 전체를 설정하는 것입니다. Theme, Navigation 기능을 사용할 때 MaterialApp에서 설정하게 됩니다. Theme 기능은 테마가 앱 전체에 적용되어야 하기 때문이고, Navigation 기능은 페이지 간의 이동이기 때문입니다.
- MyHomePage는 홈페이지를 설정하는 위젯입니다. 학교 홈페이지의 경우 입시 기간에는 입시 페이지로, 기차 홈페이지의 경우 명절 기간에는 명절 페이지로 홈페이지를 변경하는 등 자주 변경합니다.
- Drawer를 닫을 때는 pop을 해주어야 합니다.

## Display a snackbar
- SnackBar 위젯을 snackBar 변수에 저장한 후 showSnackBar 함수를 사용하여 호출하면 됩니다. 변수에 저장하지 않고 바로 파라미터로 전달할 수도 있습니다.
- SnackBar 안에는 action도 들어갈 수 있습니다.

## Update the UI based on orientation
- 2개의 열이 GridView 형태로 구성되어 있는데, 화면이 커지면 2개의 열이 3개로 늘어납니다. portrait은 초상화로, 세로 모드를 의미합니다. 세로 모드면 2개의 열, 세로 모드가 아니면 3개의 열을 보여줍니다. OrientationBuilder 위젯은 화면의 비율이 달라질 때만 호출됩니다.
- 원래는 MediaQuery를 사용하여 작업해야 하는데, OrientationBuilder를 사용하여 수월하게 작업할 수 있게 되었습니다.

## Use a custom font
- 사용하는 방법이 두 가지가 있는데, 첫 번째 방법은 asset을 사용하여 직접 저장하는 것입니다. 그러나 한글의 경우 용량이 크기 때문에 여러 개의 한글 폰트를 직접 저장하는 경우 앱의 용량이 커지게 됩니다. 이를 해결하기 위한 방법이 두 번째 방법입니다. 두 번째 방법은 구글에서 제공하는 구글 폰트 기능을 사용하는 것입니다. 이 안에는 다양한 폰트가 내장되어 있고 필요할 때 이를 동적으로 다운로드하여 사용하는 것입니다.

## Use themes to share colors and font styles
- theme을 사용하지 않는 1000개의 페이지가 있는 앱에서 appBar의 폰트 크기를 1 올려야 한다고 생각해봅시다. 그러면 개발자는 1000개의 페이지를 직접 수정해야 할 것입니다. 그러나 theme을 사용하면 theme만 수정하면 됩니다. theme 파라미터는 앱 내의 모든 페이지를 관장해야 하기 때문에 MaterialApp의 파라미터입니다.
- theme에서만 하드 코딩을 합니다. displayLarge에 하드 코딩을 한 후 appBar에서는 이를 사용합니다. 따라서 사이즈를 변경하고 싶을 때 displayLarge에 하드 코딩된 값만 수정하면 일괄 적용됩니다.

## Work with tabs
- 3~5개의 메뉴를 표현하기에 적절합니다. 이 이상의 메뉴를 표현하고 싶다면 drawer를 사용해야 합니다.
- Tab에는 아이콘 외에 텍스트도 들어갈 수 있습니다.
- TabBarView는 TabBar에 대응하여 해당하는 위젯을 보여줍니다.
- Tab을 누를 때 색, 줄, 애니메이션 등의 효과는 기본적으로 내장되어 있습니다.

## Build a form with validation
- TextFormField 위젯, validator 파라미터를 사용합니다.
- validator에서 null이 리턴되었다는 것은 유효성 검사를 통과했음을 의미합니다.
- 어떤 Form을 전송해달라고 요청하기 위해 특정 Form을 지칭해야 할 일이 있기 때문에 Form의 키를 설정해주어야 합니다. 예제에서는 _formKey로 설정했습니다.

## Create and style a text field
- 텍스트 필드는 두 가지의 스타일로 만들 수 있습니다.

## Handle changes to a text field
- 입력하는 값이 실시간으로 콘솔창에 찍히는 것을 확인할 수 있습니다.
- 타이핑을 할 때마다 추천 검색어가 달라지는 검색 창에 사용할 수 있는 기능입니다.
- 강의자료, 강의노트, 과제 등을 한 폴더에 넣으면 관리하기가 어려울 것입니다. 개발할 때도 이러한 어려움이 발생하기 때문에 이를 해결하고자 사용하는 패턴이 MVC 패턴입니다. Model은 데이터, View는 화면, Controller는 로직에 해당합니다.
- MVC 패턴을 사용하지 않고 한 번에 하는 방법도 있습니다. 예제에서는 View, Controller가 합쳐져 있습니다. 텍스트 필드는 View인데 View 안에 onChanged를 사용함으로 컨트롤러가 합쳐져 있습니다. 그러나 이러한 경우 협업 시 어려움이 발생할 수 있습니다. View만 관리하는 개발자, Controller만 관리하는 개발자로 나누어져 있기 때문입니다.
- 패턴을 분리하는 예제에서는 텍스트 필드에서 onChanged를 사용하지 않고 따로 생성한 컨트롤러를 호출합니다.

## Retrieve the value of a text field
- 대화창을 띄워주는 기능입니다.
- 오른쪽 아래에 떠있는 버튼은 FAB(Floating Action Button)입니다.
- text 함수를 사용하여 최근 값을 읽어옵니다.

## Focus and text fields
- 마우스로 클릭하지 않아도 기본으로 포커스가 설정되어 있습니다. 구글에 들어가기만 해도 검색 창에 자동으로 커서가 가 있는 것처럼 말입니다.
- 회원가입을 할 때 유효성 검사를 통과하지 못한 항목으로 바로 이동시킬 때 이 기능을 사용할 수 있습니다.

## Handle taps
- 버튼이 아닌데 버튼으로 만들어야 할 때 사용합니다.
- Container는 빈 박스입니다. 버튼을 고려하고 만든 위젯이 아니기 때문에 onTap 파라미터가 내장되어 있지 않은데, 이러한 컨테이너를 GestureDetector로 감싸주면 됩니다. GestureDetector에는 onTap 파라미터가 내장되어 있기 때문에 컨테이너를 버튼처럼 사용할 수 있게 됩니다.

## Implement swipe to dismiss
- ListView를 구성하는 방법에는 두 가지 방법이 있습니다. 메뉴의 경우 정적이기 때문에 children 파라미터를 사용해 하드 코딩을 하면 되지만, 게시판의 경우 동적으로 게시물이 계속해서 올라오기 때문에 builder를 사용해야 합니다.
- onDismissed는 사용자가 스와이프를 할 때만 호출됩니다.
- 데이터만 삭제하는 것이 아니라 화면에서도 없애야 하므로 setState() 함수를 사용해서 프레임워크에게 알려주어야 합니다. 이렇게 하면 프레임워크는 이를 체크해두었다가 해당 위젯에 변화가 생기면 다시 그려줍니다.

## Display images from the internet
- Image.asset은 내장되어 있는 이미지, Image.network는 인터넷으로부터 가져온 이미지입니다. network라는 named constructor를 사용함으로 코드를 읽기가 수월해졌습니다.

## Use lists
- 정적이므로 builder를 사용하지 않고 children을 사용했습니다.
- leading을 사용해 텍스트 앞에 아이콘도 넣었습니다. left, right 등의 표현을 사용하지 않고 leading이라는 표현을 사용한 이유는 RTL 언어(오른쪽에서 왼쪽으로 쓰는 언어)도 있기 때문입니다.

## Create a horizontal list
- 좌우로 스크롤 하는 기능입니다.
- scrollDirection을 지정하면 됩니다.

## Create a grid list
- crossAxisCount는 열의 개수입니다.

## Create lists with different types of items
- 주소록에 사용되는 기능입니다. (A로 시작하는 사람, B로 시작하는 사람, ...)

## Place a floating app bar above a list
- 웹툰 페이지에서 어떤 웹툰에 들어와 있는지 크게 보여주기 위해 뚱뚱한 appBar를 사용합니다. 스크롤을 내리면 appBar가 얇아지다가 사라지기 때문에 공간을 효율적으로 사용합니다.

## Work with long lists
- 리스트가 긴 경우 builder를 사용하면 됩니다. 동적인 방식입니다.
- 한동대 홈페이지의 경우 메뉴는 정적으로, 공지사항 등의 게시판은 모두 동적으로 구현되어 있습니다.

## Maintenance
- 앱스토어에 앱을 출시한 후에 다양한 종류의 기기에서 발생하는 에러들을 한 클라우드에 모아서 보고 싶을 때 사용하는 기능입니다.

## Animate a widget across screens
- 쇼핑몰에 물품 목록이 있는데 특정 물품을 클릭하여 물품의 디테일 페이지로 이동할 때 물품의 이미지를 그대로 이동시키고자 할 때 사용합니다.
- 이미지를 불러와서 Hero 위젯으로 감싼 후 tag를 설정하면 됩니다. 이후에 이동한 페이지에서 이를 그대로 사용하면 이미지가 유지됩니다.

## Navigate to a new screen and back
- 플러터에서는 스크린(페이지)을 루트라고 부릅니다.
- 새로운 페이지를 띄울 때 push를 사용하고, 뒤로 가기를 할 때 pop을 사용합니다.

## Navigate with named routes
- 페이지가 많을 때는 특정 페이지를 지칭할 수 있어야 합니다. 이러한 경우 페이지의 이름을 지정할 수 있습니다. 스크린, 루트라는 이름을 혼용하는 것을 확인할 수 있습니다.
- routes 안에서 찾아서 해당하는 위젯을 실행시킵니다.

## Return data from a screen
- 새로운 페이지로부터 데이터를 받아와야 할 때 사용합니다.

## Send data to a new screen
- 새로운 페이지에 데이터를 전달할 때 사용합니다.
- 예제에서 Todos에서 Todo 4를 클릭하면 새로운 페이지의 앱 바와 바디에 적용되는 것을 확인할 수 있습니다.
- push를 할 때 DetailScreen 생성자에 파라미터를 전달하면 됩니다.

# Beyond UI

## State management
- 예제에서 MyLoginScreen에서 아이디, 비밀번호를 입력한 후 로그인하면 MyCatalog로 이동합니다. MyCatalog에서 MyListItem을 Add하면 해당하는 MyListItem의 정보를 CART에 저장하고, CART는 저장 후 이를 MyListItem에게 알려 체크 표시로 변경하게 합니다. 그리고 사용자가 장바구니 모양의 아이콘을 클릭하면 CART가 MyCart에게 이를 알려 MyCart에서 이전에 Add했던 MyListItem의 정보를 확인할 수 있게 합니다. 이를 구현하기 위해서는 여러 개의 페이지 간에 상태를 공유해야 합니다.
- StatefulWidget은 자기 자신이 바뀌었을 때만 새로 그려달라고 하는 이기적인 위젯입니다. 그러나 쇼핑몰의 경우 상품 한 개를 담으면 장바구니 마크가 색이 변하고 장바구니에 상품 정보가 추가됩니다. 자기 자신이 직접적으로 바뀐 것도 아닌데 새로 그리게 됩니다. 상품 한 개를 담은 것이 여러 페이지에 영향을 미치는 것입니다. 이러한 것은 어떻게 구현할 수 있을까요? 다른 예시로, 로그인 하기 전에는 guest님 안녕하세요 라고 뜨는 것이 로그인 하게 되면 조세형님 안녕하세요 라고 웹 사이트의 모든 페이지의 상단이 바뀌게 됩니다. 어떻게 이렇게 할 수 있을까요?
- StatefulWidget은 자기 자신이 바뀌었을 때만 새로 그려달라고 요청합니다. Provider 보다 이기적인 위젯이라고 할 수 있습니다. 그러나 쇼핑몰의 경우, 상품 한 개를 담는 순간 장바구니 모양의 아이콘에 배지가 생기고, 장바구니에 상품 정보가 추가됩니다. 사용자가 직접 변경한 것은 담기 버튼 뿐인데 사용자가 직접 변경하지 않은 것들도 새로 그려지게 됩니다. 즉 상품 한 개를 담은 것이 여러 개의 페이지에 영향을 미치는 것입니다. 그리고 로그인하기 전에는 모든 페이지의 상단에 'Guest님 안녕하세요'라고 뜨던 것이, 로그인하면 '조세형님 안녕하세요'라고 바뀌게 됩니다. 로그인 한 것이 모든 페이지에 영향을 미치는 것입니다. 이를 구현하기 위해서는 특정 페이지의 상태를 다른 페이지와 공유해야 합니다.
- 로그인, 로그아웃, 상품 담기 등의 동작은 모두 state에 해당합니다. 이 state를 f에 해당하는 build()에 넣으면 UI가 새로 그려집니다. 즉, 앱의 상태가 변경되면 상태가 변경되고 사용자 인터페이스가 다시 그려집니다.
```dart
// BAD: DO NOT DO THIS
void myTapHandler() {
  var cartWidget = somehowGetMyCartWidget();
  cartWidget.updateWith(item);
}
```
- 이전에는 상태 관리를 할 때 해당하는 위젯을 가져와서 직접 값을 변경해야 했습니다. 따라서 위젯을 참조하기 위한 코드 한 줄, 위젯을 업데이트하기 위한 코드 한 줄, 총 두 줄의 코드를 페이지마다 작성해야 했습니다. 그러면 100개의 페이지가 있는 앱일 경우, 총 200줄의 코드를 작성해야 합니다. 200줄의 코드를 작성하는 과정에서 실수가 발생할 수 있고, 참조하는 위젯을 임의로 삭제할 경우 200줄의 코드에서 에러가 발생하게 됩니다. 이러한 불편함을 해결하기 위해 상태 관리 방법론이 계속해서 발전하게 되었고, Provider 패키지가 생겨나게 됩니다. 상태 관리 방법론이란, 상태가 변화할 때 앱 전체에서 이 상태를 보다 수월하게 관리하기 위한 방법에 대한 논의입니다.
- MyCatalog, MyCart 위젯이 모두 가지고 있는 데이터인 CART는 모두의 조상인 MyApp에 보관해야 합니다. 그래야 앱을 구성하는 모든 위젯에서 이 데이터에 접근할 수 있기 때문입니다.
- 영향 범위가 자기 자신인 경우에는 StatefulWidget을 사용하면 해결됩니다. 그러나 영향 범위가 앱 전체인 경우에는 Provider를 사용해야 합니다.
- 사용자가 MyListItem을 담고자 add를 클릭하면 CART에 담겨야 합니다. 그러나 CART는 MyApp에 있는데 어떻게 담을 수 있을까요? 한 가지 방법은 add가 클릭됐을 때 MyListItem이 호출할 수 있는 콜백 함수를 제공하는 것입니다. 그러나 이 방법을 사용하면 다양한 위치에서 수정해야 하는 앱 상태의 경우, 많은 콜백을 전달해야 합니다. 즉, 조상에서 앱 상태를 다루는 콜백 함수를 선언한 후, 이 함수를 생성자로 계속해서 전달하면 자식들은 위젯을 생성할 때마다 파라미터로 함수를 전달 받게 되니 조상과 연결되어 CART에 담을 수 있게 됩니다. 그러나 이렇게 하면 API를 다 망치게 됩니다. 위젯 트리가 어떤 형태로 뻗어나갈지 알 수 없고, 생성자에게 전달해야 하는 파라미터의 수에 변동이 생길 수 있기 때문입니다. 이러한 문제를 해결하면서 상태를 관리할 수 있게 하는 것이 Provider입니다.
- 위젯 트리의 조상인 MyApp을 ChangeNotifierProvider로 감싸고 CART에 해당하는 CartModel을 생성했기 때문에 모든 위젯에서 CART에 접근할 수 있게 됩니다.
- Consumer<CartModel>과 같이 작성하면 CartModel에 접근할 수 있게 됩니다. Consumer가 요구하는 것은 builder 뿐인데, builder는 ChangeNotifier가 변경되었을 때만 호출됩니다. 즉, notifyListeners()을 호출하게 되면 리스너들에게 변경되었음을 알리게 되므로 리스너에 해당하는 모든 Consumer 위젯의 builder 메소드가 호출됩니다.
- 화면에 영향을 주는 데이터를 state라 합니다. (로그인, 로그아웃, 장바구니에 담기 등) 1개의 페이지에만 있는 state일 경우 변경되었을 때 다시 그려달라고 요청하면 되므로 StatefulWidget으로 처리할 수 있습니다. 그러나 2개 이상의 페이지에서 state를 공유해야 하는 경우가 골칫거리였고, 수많은 방법론들이 나오게 됩니다.
- 한 개의 state를 변경함으로 인해 100개의 페이지에 영향을 끼쳐야 하는 경우들이 있습니다. 예를 들어, 최근에는 흔하게 볼 수 있는 페이지가 100개가 넘어가는 웹 사이트의 경우, 'Guest님 안녕하세요'라고 뜨던 것이 로그인을 하게 되면 100개가 넘어가는 모든 페이지에서 '조세형님 안녕하세요'라고 뜨게 해야 합니다. 이전에는 이를 위와 같이 처리했습니다.
- 위 코드는 위젯의 레퍼런스를 가져오는 코드 한 줄, 가져온 위젯을 업데이트하는 코드 한 줄, 총 두 줄의 코드로 구성되어 있습니다. 이러한 코드를 100번 넘게 작성해야 합니다. 이렇게 할 시 문제점은 협업을 할 때 어디까지 작성했는지를 공유하면서 누락된 게 없는지 꼼꼼하게 확인해야 한다는 점, 팀원 중 한 명이 위젯을 지운 후 소통하는 걸 깜빡했을 시 어제만 해도 잘 돌아가던 코드가 먹통이 될 수 있다는 점입니다. 이렇게 코드가 분리되어 있지 않고 강하게 결합되어 있는 경우(tightly coupling)는 협업 시 비효율적입니다.
- 이를 해결할 수 있는 가장 간단한 방법이 Provider입니다.
- CART는 state입니다. State가 모든 위젯에 영향을 끼칠 수 있게 하려면 위젯 트리의 조상에 있어야 합니다. State는 Model이라고도 합니다. 데이터를 관리하는 부분은 모두 CART 안에 있습니다.
- MyListItem 위젯에서 CART에 영향을 끼칠 수 있어야 하고, CART에서도 MyListItem 위젯, MyCart 위젯 등에 영향을 끼칠 수 있어야 합니다.
- ChangeNotifier는 CART(state)입니다. 자신이 변경되었음을 알려주어야 하기 때문입니다. 클래스 명이 CartModel인 이유는 MVC 패턴에서 Model이 데이터를 관리하는 영역이기 때문입니다. State, Model 모두 데이터를 관리하는 영역이기에 용어를 혼용해서 사용합니다.
- ChangeNotifierProvider는 CART를 MyApp에 넣기 위해 사용합니다.
- CART를 계속 watch하면서 CART가 변경될 때마다 화면을 새로 그리게 하는 방법이 있고, CART에서 자신이 변경되었다고 Consumer에게 알려주면 화면을 새로 그리게 하는 방법이 있습니다. 예제에서는 CartModel이 자신이 변경되었다고 Consumer에게 알려주면 builder가 호출되어 총 가격이 화면에 새로 그려지게 됩니다. 이름이 Consumer인 이유는 state의 데이터가 변경되었음을 알려줄 때 변경된 데이터를 소비하면서 화면에 새로 그리기 때문입니다.
- 장바구니에 담거나(add), 장바구니를 비우면(removeAll) state의 데이터가 변경된 것입니다. 이를 notifyListeners() 메소드를 사용해서 listeners(watchers, consumers, subscribers)에게 알려 화면을 새로 그려줄 것을 요청합니다.
- ChangeNotifierProvider로 위젯 트리의 조상인 MyApp을 감싸고 그 안에 state인 CartModel을 넣어준 것을 확인할 수 있습니다.

## Start thinking declaratively
- declarative는 선언형, imperative는 명령형입니다. 명령형은 값을 변경하라고 명령하는 것입니다. 예를 들어, 로그인했을 때 A님이라고 뜨게 하고 로그아웃했을 때 Guest님이라고 뜨게 하는 앱을 생각해봅시다. 앱 규모가 커지게 되면 명령형에서는 로그아웃하는 찰나에 모든 페이지에 A님을 Guest님으로 변경하는 코드를 작성해야 합니다. 이렇게 되면 앱 규모가 커짐에 따라 코드가 매우 복잡해지게 됩니다. 그러나 선언형을 사용하면 로그아웃한다는 state만 전달하면 이와 관련된 모든 페이지를 새로 그려주는 것입니다. 옛날에는 대부분 명령형이었지만 Flutter를 포함한 최근에는 선언형이 증가하고 있습니다.

## Ephemeral vs app state
- 1개의 페이지에서만 사용되는 state일 경우에는 StatefulWidget을 사용해서 관리해야 합니다. App state가 편리하다고 해서 모든 state에 대해 적용하게 되면 변수가 무수히 많아지게 되고, 굳이 앱 전체를 새로 그릴 필요가 없는 경우에도 앱 전체를 새로 그리게 됩니다. 따라서 state의 성질에 따라 StatefulWidget, Provider 중 적절한 것을 사용해야 합니다.
- 페이지 범위에서는 StatefulWidget을 사용하여 처리하면 됩니다.
- 앱 범위에서는 state를 사용해야 합니다.

## Simple app state management
- MyListItem에서 장바구니에 담기 아이콘을 클릭하면 CART가 업데이트되어야 합니다.
- CART가 업데이트되면 MyCart에서는 이 변화를 감지하고 화면을 새로 그려야 합니다.
- 위 2가지 사항이 역으로도 적용되어야 합니다. 결론적으로, CART를 업데이트할 수 있어야 하고, 업데이트 되었음을 알릴 수도 있어야 합니다.
```dart
void myTapHandler() {
  var cartWidget = somehowGetMyCartWidget();
  cartWidget.updateWith(item);
}
```
- 위 코드는 협업 시 문제점을 초래합니다. 로그인 페이지를 담당하는 동안 다른 팀에서도 수많은 페이지를 만들고 있습니다. 그 각각의 페이지를 직접 불러와서 로그인 시 업데이트해줘야 한다면, 위 코드가 엄청나게 반복될 것입니다. 심지어 다른 팀에서 기존에 있던 페이지를 삭제하게 되면 위 코드 중에서 작동하지 않는 코드가 발생할 것입니다.
- 위 코드는 모든 페이지에 CART가 존재하고 CART에 아이템을 추가할 때마다 모든 페이지를 직접 불러와서 업데이트하는 것입니다.
```dart
void myTapHandler(BuildContext context) {
  var cartModel = somehowGetMyCartModel(context);
  cartModel.add(item);
}
```
- 위 코드는 모든 페이지에 공유되는 CART라는 state를 만들고 아이템을 추가할 때 이 CART라는 state를 가져와서 추가하는 것입니다.
- Flutter 팀에서 이를 사용하게끔 만든 내장 기능이 있지만, 이를 더 단순하게 사용할 수 있게 외부 개발자가 만든 패키지가 Provider입니다.
- Provider를 사용하기 위해서는 아래 3가지 개념을 알아야 합니다.
- ChangeNotifier: CART라는 state, 중요한 데이터를 가지고 있고, 이 데이터를 관리할 수 있는 메소드들도 가지고 있습니다.
- ChangeNotifierProvider: CART라는 state를 두는 곳
- Consumer: CART라는 state의 변화를 감지하고 다시 그리는 곳
- add(), removeAll(): 위로 올라가는 화살표
- notifyListeners(): 아래로 내려가는 화살표(Listener들아, Consumer들아, Subscriber들아, CART라는 state에 변화를 주었다는 걸 알리노니 들어라!)
```dart
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (context) => CartModel(),
      child: const MyApp(),
    ),
  );
}
```
- 앱의 구조가 단순하다면 최상위 위치에 state를 두어도 됩니다. 그러나 네이버 안에 주니어네이버가 있는 경우, 주니어네이버에서만 따로 공유하는 state가 있을 수 있기 때문에 이런 때에도 최상위에 state를 두면 안 될 것입니다.
```dart
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (context) => CartModel()),
        Provider(create: (context) => SomeOtherClass()),
      ],
      child: const MyApp(),
    ),
  );
}
```
- App State는 2개 이상 사용할 수 있습니다.
```dart
// DO THIS
return HumongousWidget(
  // ...
  child: AnotherMonstrousWidget(
    // ...
    child: Consumer<CartModel>(
      builder: (context, cart, child) {
        return Text('Total price: ${cart.totalPrice}');
      },
    ),
  ),
);
```
- 업데이트가 필요한 부분만 Consumer로 둘러싸야 합니다. 업데이트가 필요하지 않은 전체 페이지를 Consumer로 둘러쌌을 때, 전체 페이지가 거대하다면 실행 시 버벅거릴 수 있습니다. 
- Consumer 위젯으로 둘러싸는 방법이 있고, watch 메소드를 사용해 state의 변화를 감지하게 할 수도 있습니다.

## List of state management approaches
- Provider 외에도 다양한 선택지들이 있습니다.
- Flutter는 언어가 아닙니다. Dart가 언어고 Flutter는 프레임워크입니다. 프레임워크는 원활한 협업을 제공하기 위한 틀입니다. 프레임워크를 사용하기 위해서는 프레임워크의 룰을 따라야 합니다. 그러나 프레임워크만으로 모든 것을 만들 수는 없기 때문에, 오픈소스 커뮤니티에서 다른 개발자들이 만든 라이브러리를 사용해야 합니다.

## Networking
- 날씨 API, 주식 API를 불러오고자 할 때만 사용하면 됩니다.

# Your first Flutter app

## 1. Introduction
- 유튜브 영상을 시청합니다.

## 2. Set up your Flutter environment
- 프로그램을 작성한 후 테스트할 때, 다양한 방법이 있지만 그 중에서 Android, iOS 기반의 시뮬레이터, 에뮬레이터 또는 휴대폰 단말기를 사용해 테스트할 것을 권장합니다. 왜냐하면 이러한 환경에서만 테스트할 수 있는 기능들이 있기 때문입니다.

## 3. Create a project
- 단축키를 익힐 것을 권장합니다.
- 이전 프로젝트 폴더를 훼손하지 않기 위해, 새로운 과제를 수행할 때마다 새로운 프로젝트 폴더를 생성해야 하고 이름을 다르게 설정해야 합니다.
- pubspec.yaml 파일은 앱에 포함하고자 하는 asset, package, font 등을 작성하는 파일입니다.
- 예제에서는 pubspec.yaml 파일에 english_words, provider 패키지를 추가했습니다. 패키지에 대한 정보는 pub.dev 사이트를 통해 확인할 수 있습니다. 이 사이트는 사용자들이 만든 패키지를 공유하는 오픈 소스의 장입니다.
```dart
english_words: ^4.0.0
```
- 4.0.0 버전 이상의 english_words 패키지를 사용하겠다고 명시만 해놓은 것입니다. 이 패키지는 클라우드에 있기 때문에 다운로드하는 과정이 필요합니다. 다운로드하기 위해서는 main.dart에서 english_words 패키지를 import 해야 합니다.
- linter를 사용해 팀의 코드 스타일을 통일시킬 수 있습니다. 팀원들끼리 코드 스타일을 통일시키기 위한 규칙을 만든다고 하더라도 이 규칙을 모두 기억하면서 개발하는 것은 불가능에 가깝기 때문에, linter라는 툴을 사용해 정해놓은 코드 스타일을 지킬 것을 요구하는 것입니다. 지키지 않는다고 해서 컴파일러에서 에러가 발생하지는 않지만 warning이 발생할 수 있습니다. 예제에서 rules를 false로 설정하는 것은 규칙 중 일부를 해제하는 것입니다.
- 자각하지 못했을 수도 있지만, 우리는 이미 구글 팀에서 정해놓은 코드 스타일 규칙을 따르고 있는 것입니다.
- 프로덕션 코드에 print문을 사용할 수 있게 하는 것은 바람직하지 않습니다. 중요한 정보 또는 힌트가 print문을 통해 표시될 위험이 있기 때문입니다. 따라서 avoid_print라는 이름의 규칙을 정해 기본적으로는 print문을 사용하는 것을 막고 있습니다. 이를 해제하고자 한다면 false로 설정하면 됩니다.
- lib/main.dart는 프로그램의 시작 지점입니다.
- 지금까지 사용해왔던 material 패키지 외에 english_words, provider 패키지를 클라우드로부터 다운로드 받기 위해 import 합니다.
- 프로그램을 실행시키면 main() 함수에서 시작합니다.
```dart
runApp(MyApp());
```
- 앱을 구성하는 위젯 트리의 조상을 MyApp()으로 설정하겠다는 것입니다. 이렇게 하면 Flutter 프레임워크는 조상에서 시작하여 가장 아래에 있는 자식까지 내려간 다음에 더 내려갈 자식이 없으면 그려서 사용자에게 보여줍니다.
- build()가 가장 중요합니다.

## 3. Create a project
- 앱 상태를 공유해야 하므로 앱 전체를 관장하는 단계의 MaterialApp을 ChangeNotifierProvider로 감싸고 CART에 해당하는 MyAppState를 생성합니다. 이로 인해 앱의 모든 위젯이 MyAppState에 접근할 수 있게 됩니다.
- CART는 본인이 변경되기도 하지만 본인이 변경되었다는 것을 MyListItem, MyCart에게 알려주기도 하므로 ChangeNotifier를 상속합니다.
- WordPair 위젯은 english_words 패키지의 위젯으로, random() 메소드를 사용하게 되면 랜덤으로 합성어를 만들어줍니다.
- appState 변수는 계속해서 MyAppState를 주시하고 있습니다. 따라서 MyAppState가 업데이트 되면 이를 주시하고 있는 appState도 업데이트 됩니다. appState가 MyAppState를 주시하고 있으므로 current에 접근할 수 있게 되고, appState.current를 통해 최신 합성어를 받아올 수 있습니다.
- CART는 다른 위젯들이 구독한 후 주시하면서 사용하기도 하고, 변경되었을 때 이를 다른 위젯들에게 알리기도 합니다.
- MyAppState 클래스에는 MyHomePage 클래스와 관련된 내용이 하나도 없습니다. 즉 자신을 구독하는 위젯이 어떤 위젯인지, 얼마나 있는지 관심이 하나도 없다는 것입니다. 그리고 MyHomePage 클래스에서 watch를 할 때 MyAppState 클래스에서 current가 어떻게 만들어지는지 관심이 하나도 없습니다. 따라서 MyAppState 클래스, MyHomePage 클래스를 서로 다른 개발자가 개발했다고 하더라도 문제 될 것이 없다는 것입니다. 그리고 서로 다른 클래스에서 watch를 설정하는 것만으로 다른 클래스의 current를 사용할 수 있다는 것도 매우 편리합니다.

## 4. Add a button
- notch는 스마트폰의 상태 바 부분이 부분적으로 골짜기처럼 아래로 내려와 있는 것을 말합니다.
- ElevatedButton은 버튼의 종류 중 하나로 약간 튀어나와 있는 버튼입니다.
- ChangeNotifier 클래스를 상속하면 자신이 변경되었을 때 자신을 구독하고 있는 위젯들에게 자신이 변경되었음을 알릴 수 있습니다. 이는 notifyListeners() 메소드를 사용하여 알릴 수 있습니다.
- getNext() 함수에서는 새로운 합성어를 하나 받아온 다음 자신이 변경되었음을 자신을 구독하는 모든 리스너들에게 알립니다.

## 5. Make the app prettier
- Theme 외에는 하드 코딩을 하지 않는 것이 좋습니다. 예제에서도 Card 안에서 특정한 색을 하드 코딩하지 않고 primary라고 작성했기 때문에, Theme만 수정하면 이 색도 바뀌게 됩니다.
- Theme.of(context)는 무엇일까요? 예를 들어, 네이버의 기본 색은 녹색입니다. 그러나 네이버 하위의 주니어네이버의 경우 기본 색이 노란색이라고 합시다. 그러면 context를 사용하게 되면 위로 올라가다가 Theme를 만나게 되면 해당 Theme를 적용합니다. 따라서 주니어네이버 하위 위젯들은 모두 올라가다가 노란색으로 지정된 Theme를 만나게 될 것이기 때문에 노란색이 되고, 주니어네이버의 하위 위젯이 아닌 위젯들은 끝까지 올라가서야 녹색으로 지정된 Theme를 만나게 될 것이기 때문에 녹색이 됩니다. 즉, 이 context 안에서의 Theme으로 설정하겠다는 것입니다.
- copyWith은 수많은 textTheme의 property 중 일부만 바꾸기 위한 것입니다. color만 변경하기 위해 copyWith을 사용한 것을 확인할 수 있습니다.
- 접근성을 고려해 사용자 친화적인 앱을 만들기 위해 다양한 기능들을 지원하고 있습니다.
- Widget inspector를 사용해 위젯 디버깅을 할 수 있습니다. 예제에서 widget inspector를 사용해 가운데 정렬이 되지 않는 이유가 가로의 범위가 한정되어 있기 때문이라는 것을 확인할 수 있습니다. 따라서 이를 Center로 감싸주면 가로의 범위가 전체 범위로 확장되어 가운데 정렬을 할 수 있게 됩니다.
- Column을 Center로 감쌀 때 잘라내기, 붙여넣기 등의 작업을 하지 않고 리팩토링으로 간단하게 할 수 있습니다.
- lightstream과 Next 사이에 여백을 주고자 할 때 lightstream 아래에 margin을 설정하거나 Next 위에 margin을 설정할 필요 없이 사이에 SizedBox를 넣음으로 수행할 수 있습니다. 이 방법이 직관적입니다.

## 6. Add functionality
- Home 페이지에서 Like 버튼을 누르면 Home 페이지의 Like 옆의 하트 모양 아이콘이 꽉 찬 하트 모양 아이콘으로 변경되어야 하고, 해당 단어가 Favorites 페이지에 저장되어야 하므로 합성어 리스트는 2개의 페이지에서 공유하는 state입니다. 따라서 state는 ChangeNotifier이므로 이 안에 합성어 리스트를 저장하기 위한 변수를 선언해야 합니다.
- toggle은 켜고 끄는, 넣고 빼는 등의 동작을 의미합니다. 예제에서는 Like를 눌렀다가 다시 누르는 동작에 해당합니다.
- notifyListeners()는 이 state를 사용하는 페이지가 얼마나 되는지 알 수 없지만 자신이 바뀌었다는 것을 모든 listeners(watchers, subscribers, consumers)에게 알립니다.
- Like 버튼과 Next 버튼을 한 줄에 나열해야 하므로 Row로 감싸야 합니다. 리팩토링을 사용해 간편하게 감쌀 수 있습니다.
- Like 버튼을 누를 때마다 toggleFavorite 메소드를 호출해야 합니다.
- 이 예제에서 아쉬운 점은 icon을 따로 선언하지 않고 ternary operator로 대체할 수 있었다는 점입니다. icon을 따로 선언하고 이 icon을 사용하게 될 경우, 선언한 위치와 사용하는 위치 사이가 길어질 경우 코드를 읽을 때 스크롤을 위아래로 움직여가며 이해해야 하므로 불편합니다. 이것이 익명 함수, fat arrow와 같은 한 줄 코드를 사용하는 이유입니다.

## 7. Add navigation rail
- 집 모양 아이콘, 하트 모양 아이콘이 위치한 곳이 navigation rail입니다. 화면을 줄이면 아래로 내려가고 화면을 늘리면 아이콘 옆에 텍스트가 표시됩니다. 이렇게 짜는 것을 responsive하게 짠다고 합니다.
- selectedIndex는 기본으로 어떤 것을 선택하게 할 것인 지에 대한 것입니다. 예제에서는 0으로 설정되어 있으므로 기본으로 Home 페이지가 선택되어 있습니다.
- extended가 false이므로 텍스트는 보이지 않고 아이콘만 보입니다.
- Expanded는 남은 여백을 누가 차지할 지에 대한 것입니다.
- StatelessWidget을 StatefulWidget으로 변경할 때도 리팩토링을 사용해서 간편하게 변경할 수 있습니다.
- StatefulWidget에서 사용하는 setState 메소드는 새로 그려달라고 요청하는 메소드입니다. 따라서 예제에서 onDestinationSelected 되었을 때 selectedIndex에 value를 할당하고 새로 그려달라고 요청합니다. 이를 실행하면 navigation rail에서 페이지를 클릭했을 때 선택되었다는 표시가 뜨는 것을 확인할 수 있습니다.
- switch 문을 사용해서 navigation rail에서 페이지를 선택할 때 대응하는 페이지를 보여주게 할 수 있습니다. 아직까지는 Favorites 페이지에 대응하는 페이지를 만들지 않았으므로 Placeholder 위젯으로 대체한 것을 확인할 수 있습니다.
- Responsive하게 만들기 위해서는 LayoutBuilder 위젯을 사용하면 됩니다.
- 600 이상이면 extended가 true가 되어 label이 보이게 되고, 미만이면 false가 되어 보이지 않게 됩니다.

## 8. Add a new page
- Placeholder를 대체할 페이지는 state를 사용해야 하는 페이지입니다. 합성어 리스트가 한 줄로 나열되므로 ListView, GridView 중 ListView를 사용해야 합니다.
- list 안에 for 문을 넣을 수 있습니다. 따라서 for 문과 list가 분리되어 코드를 위아래로 오가며 불편하게 이해할 필요 없이 책을 읽듯이 자연스럽게 이해할 수 있습니다. 익명 함수, ternary operator, fat arrow 모두 이러한 불편함을 해소하기 위한 것입니다.
- messages는 list of string입니다. 위 코드를 map 메소드를 사용해 한 줄로 간결하게 표현할 수 있습니다. map 메소드는 message에서 반복문을 돌리면서 messages에서 m을 받아 Text(m)을 반환합니다. messages의 모든 string 타입의 element들을 Text 위젯으로 변환해주는 것입니다.
- 이 예제에서는 Consumer, watch 2가지 방법 중 watch 방법을 사용했습니다.
- ListView를 사용할 때 리스트를 나열하기 위해 ListTile을 주로 사용합니다.
- left 대신 leading, right 대신 trailing이라는 표현을 사용하는 이유는 아랍어처럼 오른쪽에서 왼쪽으로 쓰는 언어도 있기 때문입니다.

## 9. Next steps
- Home 페이지에서 Next 버튼을 누르면 위에 HistoryListView가 보입니다.
- Favorites 페이지에서 ListView가 GridView로 바뀌었습니다.
- 화면이 좁아졌을 때 navigation rail이 아래로 내려가는 것을 통해 LayoutBuilder 안에 새로운 코드가 추가되었음을 추측할 수 있습니다.
- onTap, onDestinationSelected는 비슷한 개념입니다.
- semanticLabel은 시각 장애인을 위한 것입니다.
- HistoryListView 클래스는 예쁘게 꾸미고 싶다면 보면 됩니다.

# Designing a Flutter UI

## How to debug layout issues with the Flutter Inspector
- 오버플로우가 발생했을 때, 코드를 변경할 수도 있지만 Flutter Inspector를 사용해 수치를 조정해볼 수 있습니다.

## Building Beautiful Transitions with Material Motion for Flutter
- 어떤 경우에 어떤 Material Motion을 사용하는 것이 적절한 지에 대해서도 이미 연구가 되어 있습니다.

## Take your Flutter app from boring to beautiful
- m3.material.io 사이트는 전세계에서 가장 많이 사용되는 디자인 시스템입니다. Guidelines 탭을 통해 앱을 보다 예쁘고 직관적이게 꾸밀 수 있습니다.

## Adaptive Apps in Flutter
- 화면 크기에 따라 레이아웃 또는 기능이 달라지는 것을 responsive하다고 합니다.
- 화면 크기를 넘어서서 기기에 따라 레이아웃 또는 기능이 달라지는 것을 adaptive하다고 합니다.

## Building a game with Flutter and Flame
- Flutter에 Flame이라는 것을 연결하면 게임을 만들 수 있습니다.

# MDC-101 Flutter: Material Components Basics

## 1. Introduction
- 이러한 디자인을 만들 것입니다.

## 2. Set up your Flutter development environment
- 환경설정입니다. 초급자를 위한 자료임을 알 수 있습니다.

## 3. Download the codelab starter app
```dart
import 'package:flutter/material.dart'; // 다양한 버튼들이 포함되어 있는 패키지입니다.

class LoginPage extends StatefulWidget { // StatefulWidget은 2개의 클래스로 구성됩니다.
  const LoginPage({Key? key}) : super(key: key);

  @override
  _LoginPageState createState() => _LoginPageState(); // StatefulWidget을 상속받는 클래스는 State만 생성하고 아무것도 하지 않습니다. 패턴처럼 정형화되어 있기 때문에 그대로 사용하면 됩니다.
}

class _LoginPageState extends State<LoginPage> { // 본론은 이 클래스에 들어 있습니다.
  // TODO: Add text editing controllers (101)
  @override
  Widget build(BuildContext context) {
    return Scaffold( // 한 페이지의 레이아웃을 관장합니다.
      body: SafeArea( // notch display 때문에 가려지는 것을 적절하게 케어합니다.
        child: ListView( // ListView는 스크롤이 가능하고, Column은 스크롤이 불가능합니다.
          padding: const EdgeInsets.symmetric(horizontal: 24.0),
          children: <Widget>[
            const SizedBox(height: 80.0),
            Column( // ListView 안에 Column이 쓰였습니다. 다이아몬드와 텍스트는 스크롤에 관련 없게 만들겠다는 것입니다.
              children: <Widget>[
                Image.asset('assets/diamond.png'),
                const SizedBox(height: 16.0), // SizedBox를 사용해 여백을 설정하는 것이 직관적입니다.
                const Text('SHRINE'),
              ],
            ),
            const SizedBox(height: 120.0),
            // TODO: Remove filled: true values (103)
            // TODO: Add TextField widgets (101)
            // TODO: Add button bar (101)
          ],
        ),
      ),
    );
  }
}
```
- TODO 주석을 다는 것은 매우 좋은 습관입니다. 잠깐 어디 다녀오는 사이에 해야 할 일을 잊어버릴 수 있는데, TODO 주석을 통해 이를 방지할 수 있기 때문입니다.

## 4. Add TextField widgets
```dart
// TODO: Add TextField widgets (101)
// [Name]
TextField(
  decoration: const InputDecoration(
    filled: true,
    labelText: 'Username',
  ),
),
// spacer
const SizedBox(height: 12.0),
// [Password]
TextField(
  decoration: const InputDecoration(
    filled: true,
    labelText: 'Password',
  ),
  obscureText: true, // 비밀번호이므로 타이핑 할 때 가려집니다.
),

* Material 패키지 안에는 각종 디자인이 적용된 컴포넌트들이 내장되어 있습니다.

<5. Add buttons>
* 어떤 경우에 어떤 버튼을 사용해야 하는지 Buttons 페이지에서 확인할 수 있습니다.

// TODO: Add button bar (101)
OverflowBar( // children을 row 형태로 나열합니다.
  alignment: MainAxisAlignment.end,
  // TODO: Add a beveled rectangular border to CANCEL (103)
  children: <Widget>[
    // TODO: Add buttons (101)
  ],
),

    // TODO: Add buttons (101)
    TextButton(
      child: const Text('CANCEL'),
      onPressed: () { // onPressed 안에 null을 넣지 않고 익명 함수라도 넣어놓는 이유는, null을 넣을 시 이 버튼이 비활성화된 버튼으로 표시되기 때문입니다. 그러나 아직 로직만 짜지 않았을 뿐 사용할 버튼이므로 익명 함수라도 넣어서 사용할 버튼임을 표시하는 것입니다.
        // TODO: Clear the text fields (101)
      },
    ),
    // TODO: Add an elevation to NEXT (103)
    // TODO: Add a beveled rectangular border to NEXT (103)
    ElevatedButton(
      child: const Text('NEXT'),
      onPressed: () {
    // TODO: Show the next page (101) 
      },
    ),

  // TODO: Add text editing controllers (101)
  final _usernameController = TextEditingController(); // Flutter에서는 View와 Controller를 합칠 수도 있고, 분리할 수도 있습니다. 그러나 분리하는 것이 관리에 용이하기 때문에 선호되는 추세입니다. 이 코드에서도 Controller를 따로 선언하고 있습니다.
  final _passwordController = TextEditingController();

// TODO: Add TextField widgets (101)
// [Name]
TextField(
  controller: _usernameController, // 선언한 Controller를 추가해줍니다.

    // TODO: Clear the text fields (101)
    _usernameController.clear(); // Controller에 내장된 메소드를 사용해 로직을 구현합니다.
    _passwordController.clear();

        // TODO: Show the next page (101) 
        Navigator.pop(context); // 새로운 페이지로 이동해야 하므로 push를 해야 할 것 같은데 왜 pop을 했을까요? 이러한 궁금증이 들었다면 이 코드가 어떻게 작성되어 있는지 전체적인 코드를 살펴야 할 때입니다.
```
- 페이지별로 dart 파일을 만들어놓으면 개발이 용이합니다.
- 소스 코드가 저장된 깃헙에 가면 페이지별로 dart 파일을 나눈 것을 확인할 수 있습니다. 협업을 용이하게 하기 위함입니다.
- 다른 사람이 작성한 코드를 이해하는 것이 중요합니다.
- main.dart에서 최상위 위젯으로 설정한 위젯을 보기 위해서는 app.dart로 가야 합니다.
- app.dart에서 routes table은 주소에 이름을 지정하는 것입니다. 페이지가 많아질 경우에 페이지를 구분하기 위해서도 사용하고, dynamic linking이라고 특정 페이지를 다른 사람에게 공유할 때 다른 사람이 링크를 클릭하면 특정 페이지로 들어가지게 하기 위해서도 사용합니다.
- MaterialApp API에서 initialRoute, routes의 쓰임새를 알 수 있습니다. Flutter 팀에서는 1~4 순서대로 찾아봅니다. 그 밑에 있는 내용이 중요한데, initialRoute 링크를 타고 가면 initialRoute의 쓰임새를 알 수 있습니다. 웹페이지에 처음 접속했는데 뒤로 가기가 가능한 경우가 있습니다. 처음 접속한 웹페이지인데 어떻게 뒤로 가기가 가능한 걸까요? 바로 deep linking 방식을 사용했기 때문입니다. initialRoute에 /a/b/c를 지정했다고 가정합시다. 그러면 시스템에서는 자동으로 /, /a, /a/b, /a/b/c 순서로 스택에 push를 해줍니다. (엄청나게 빠른 속도로 push하기 때문에 스택 상 가장 위에 있는 /a/b/c 페이지가 보이게 됩니다.) 따라서 위 코드에서 next page를 보여주기 위해 pop을 하는 것입니다. initialRoute가 /login이기 때문에 시스템이 자동으로 스택에 /, /login 순서대로 push 해줍니다. 여기서 pop을 하면 /가 보입니다. 따라서 LoginPage에서 HomePage로 가기 위해 pop을 하는 것입니다.

# MDC-102 Flutter: Material Structure and Layout

## 1. Introduction
- 앱 바는 햄버거 버튼, 돋보기 모양의 아이콘, 필터 모양의 아이콘 등으로 구성되어 있습니다.
- 바디는 ListView가 아닌 GridView로 되어 있습니다. 2개 이상의 열이 있으면 GridView입니다.
- 각 요소는 Card로 되어 있습니다. Card 안에는 상품의 이미지, 상품의 이름, 상품의 가격이 적혀 있습니다.
- 개발할 때 만들어가는 순서를 예의주시하기 바랍니다.

## 2. Set up your Flutter development environment

## 3. Download the codelab starter app

## 4. Add a top app bar
- 안드로이드의 경우 타이틀이 앱 바의 왼쪽에 정렬되고 아이폰의 경우 타이틀이 앱 바의 가운데에 정렬되는데 이는 기본적으로 이렇게 설정되어 있는 것이므로 신경쓰지 않아도 됩니다.
- 하나하나 구현할 때마다 실행해보기 바랍니다. 한꺼번에 구현한 후 실행하여 문제가 발생하면 어느 단계에서 문제가 발생했는지 파악하는 것이 어려워집니다.
- SemanticLabel만 알면 접근성을 지원할 수 있습니다.

## 5. Add a card in a grid
- childAspectRatio는 가로 세로 비율입니다.
- 샘플로 Card를 하나만 만든 상태입니다.

## 6. Make a card collection
- 위에서 샘플로 Card를 하나만 만들고 잘 출력되는 것을 확인했다면 여러 개의 Card를 만들었을 때도 잘 출력되는지 확인해보고 싶을 것입니다. 지금까지는 이러한 상황에서 샘플로 만든 Card를 복사 붙여넣기해서 확인했을 것입니다. 그러나 List에 내장된 generate라는 메소드를 사용해서 count만큼 생성할 수 있습니다. 예제에서는 이를 사용하기 좋게 함수 형태로 만들었습니다. 그리고 children 자리를 _buildGridCards(10)로 교체해주면 10개의 Card가 출력됩니다.
* List<Card>는 List of Card라 읽습니다.
```dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart'; // intl은 internalization의 약자입니다.

import 'model/product.dart';
import 'model/products_repository.dart';
```
- OOP를 생각해보면 각 Card에 들어가는 정보는 클래스로 만들기 좋습니다. 여러 개의 정보가 한 개의 틀에 들어가 있기 때문입니다. model/product.dart에 가보면 Product라는 클래스가 만들어져 있습니다. 이는 위젯을 상속받지 않았으므로 위젯이 아니라 자바에서의 클래스와 같은 클래스입니다. isFeatured는 이벤트 상품인지 아닌지 등 특징 여부인데 이 예제에서는 사용하지 않습니다. Card에 사용되는 이미지들의 이름은 0-0.jpg부터 시작합니다.
- 위에서 Product라는 클래스를 생성함으로 틀은 만들었습니다. 그렇다면 이제 샘플 데이터들을 만들어야 합니다. 샘플 데이터를 만들 때는 Product 타입의 오브젝트를 생성하면 됩니다. 여러 개의 샘플 데이터를 만들 것이므로 Product 타입의 오브젝트를 List 형태로 생성하면 사용하기 좋을 것입니다. 이는 model/products_repository.dart에서 확인할 수 있습니다. List<Product>를 반환하는 loadProducts 함수를 만들어놓은 것을 확인할 수 있습니다.
- 앞에 new가 생략되어 있습니다. 따라서 이는 Product 타입의 오브젝트입니다. 여기서 120을 넣었는데 화면에는 $120.00으로 출력됩니다. 어떻게 한 것일까요? 이는 package:intl/intl.dart 패키지에 있는 위젯을 사용해서 formatter를 만들고 formatter.format(product.price)와 같이 사용하여 구현한 것입니다.
- 위 과정을 통해 샘플 데이터를 모두 만들었다면, List<Product> products = ProductsRepository.loadProducts(Category.all);와 같이 가져다 쓸 수 있습니다.
- 지금은 샘플 데이터가 있으므로 Empty 상태가 아니지만, 예제에서처럼 Empty 상태에 대처하는 코드를 작성하는 것이 좋습니다.
```dart
return products.map((product) {
    return Card(
```
- products는 List<Product> 타입의 데이터입니다. 이 안에는 데이터만 있으므로 이를 화면에 출력할 때는 위젯으로 변환해주어야 합니다. List 안에서 반복문을 돌리고 싶을 때는 map 메소드를 사용하면 됩니다. products 안의 데이터 한 개를 product에 넣고 이를 Card 위젯으로 변환해주는 것을 확인할 수 있습니다. 이 안에서는 이전에는 다이아몬드 이미지 등 하드 코딩했던 것들을 오브젝트의 데이터로 치환합니다. 여기서 map은 A 타입을 B 타입으로 변환하고자 할 때 요긴하게 사용할 수 있다는 것을 알 수 있습니다.
- 여기까지 만들었을 때 이미지가 Card에 가득 차지 않은 것을 알 수 있습니다. 어떻게 가득 차게 하여 공간을 효율적으로 사용할 수 있을까요? fit: BoxFit.fitWidth를 설정하면 됩니다. 이렇게 하면 위아래가 잘리더라도 이미지를 가로로 늘려줍니다. 복잡한 수치 계산을 할 필요가 없습니다.
