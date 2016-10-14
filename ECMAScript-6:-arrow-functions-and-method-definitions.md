자바스크립트에서는 메소드의 생성에 대한 관점을 파악하기 힘든데, this라는 변수의 경우는 다루기 힘들다. ECMAScript 6은 1. arrow function 2. method 정의라는 2개의 construct를 통해서 쉽게 만들었다.

1. 용어
- 호출 가능한 객체
	1) subroutine 
	"subroutine"은 자신에게 존재하고, 직접적으로 호출된다. 일반적으로, "function"이 더 좋은 단어 일 것이지만, javascript에서는 더 넓은 의미를 가지고 있다. 따라서, JavaScripters 는 일반적으로 subroutine에게 "non-method function"이라고 불린다. (subroutine은 callback, procedure등으로 불릴 수 있지만 더 좋은 단어를 못 찾겠음)

	* 참고 : subroutine
	서브루틴(한 프로그램 내에서 필요할 때마다 되풀이해서 사용할 수 있는 부분적 프로그램)

	2) method
	method는 객체의 부분이며, 객체를 통해서 호출된다. (객체 = method 는 아님)

- JavaScript에서는, subroutine과 method는 모두 function들에 의해서 구현된다. 예를 들면,
    var obj = {
        myMethod: function () {
            setTimeout(function () { ... }, 0);
        }
    }
	
	myMethod는 method이고, setTimeout은 subroutine이다. 어떠한 function이 호출되던지, lexical scopes 또는  dynamic scopes 2가지 scope이다.
	1) lexical scope : 구조적으로 둘러싼 것
	2) dynamic scope : function을 호출한 function 등
	
	Free variables : function 내에서 정의되지 않음 => lexical scopes로 간주
	
	
- Function은 method  구현에 의해서 작동한다. method가 호출된 오브젝트를 참조하는 this라는 특별한 변수를 가지고 있다. Free variables와는 다르게, this는 둘러싼 lexical scopes를 참조하지 않는다. 호출을 통한 function으로 전달된다. function이 this를 동적으로 받으면, 이것을 dynamic this라 부른다.

- Function은 subroutine의 구현에 의해서 작동하지 않는데, this가 여전히 dynamic하기 때문이다. 이 subroutine 호출은 strict mode에서 undefined에서 global object로 세팅한다. subroutine은 자체로 this가 쓸모가 없지만, 둘러싼 method와 함께하기때문에 접근이 불가능하다. 예를들면,
    var jane = {
        name: "Jane",
        
        logHello: function (friends) {
            var that = this;  // (*)
            friends.forEach(function (friend) {
                console.log(that.name + " says hello to " + friend)
            });
        }
    }
	forEach의 argument는 subroutine이다. (*)를 변수에 할당해줘야 하는데, logHello의 this에 접근할 수 있다. 명확하기, subroutine은 lexical this를 가져야만 한다. this는 다른 free variables와 같이 여기거나 둘러싸인 lexical scopes에 참조할 수 있다. that = this는 좋은 대안이다. 이것은 lexical this와 비슷하게 한다. bind를 사용한 대안은 아래와 같다.

    var jane = {
        name: "Jane",
        
        logHello: function (friends) {
            friends.forEach(function (friend) {
                console.log(this.name + " says hello to " + friend)
            }.bind(this));
        }
    }
	 forEach의 argument는 this의 위한 고정된 값이다. call이나 apply를 통해서도 바꿀 수 없다. 이와 같이 lexical this 처럼 동작하는데에는 3가지 문제점이 있다.
	 1. 당신은 변덕스러운 this가 어떻게 동작하는지 알아야만 한다.
	 2. 당신은 계속적으로 lexical this처럼 동작할 때 조심해야한다. 이것은 자동적이어야 하지만, 전체적인 생각을 요하지는 앟ㄴ느다. 이러한 현상은 퍼포먼스와 메모리 소비를 발생시킨다. 그래서 필요가 없다면 하기 싫을 것이다.
	 3. 더 많은 타입과 어수선함이 있다.

2. Arrow functions
ES6에서 Arrow functions는 subroutine과 일반적인 function에 더 적합하게 되어있다. 왜냐하면 lexical this를 가지고 있기 때문이다. forEach를 사용한 예제는 아래와 같다.
    let jane = {
        name: "Jane",
        
        logHello: function (friends) {
            friends.forEach(friend => {
                console.log(this.name + " says hello to " + friend)
            });
        }
    }
	 =>는 CoffeeScript와 호환되어 선택되었다.
	 argument의 명시
	() => { ... } // no argument
     x => { ... } // one argument
    (x, y) => { ... } // several arguments
	 body의 명시
	x => { return x * x }  // block
    x => x * x  // expression, equivalent to previous line 
	이 block은 일반 function body와 동일하게 작동한다. 예를 들면, 하나의 값을 리턴해야한다고 치자. 표현 body와 함께, 이 표현은 암묵적으로 항상 리턴이 된다. block body에 추가적으로 표현 body를 추가한다는 것은 object literal 표현식을 원하는 것이므로, 괄호를 넣어야한다.
	표현 body를 가진 arrow function이 얼마나 코드를 줄이는지 보자.
	비교:
	let squares = [ 1, 2, 3 ].map(function (x) { return x * x });
    let squares = [ 1, 2, 3 ].map(x => x * x);

2.1 lexical this의 구현
arrow function에서, lexical this는 다음과 같이 구현된다. 
 x => x + this.y
 는 아래 식을 간소화 시킨다.
 function (x) { return x + this.y }.bind(this)
이 표현식은 2가지 function을 만든다. 1. 파라미터 x와 dynamic this를 가진 익명 함수 2. bind 결과를 가진 bound function. arrow function은 bind를 통해 생성된것처럼 작동한다. bind를 통해 생성되었던것처럼 Arrow function이 작동하는 동안, 적은 메모리를 소비한다. : 한개의 객체만 생성되면, this로 둘러싸인 함수에 직접적으로 바인딩 된다.

2.2. Arrow functions vs normal functions
arrow function은 normal function가 3가지 차이점이 있다. 1. Arrow function은 this에 항상 바운드 된다. 2. 생성자로 사용할 수 사용될 수 없다. 3. 내부 method를 가지고 있지 않다. 예) Construct(new를 통해서 생성되는 일반 함수), prototype이라는 프로퍼티
따라서, new (() => {}) 는 항상 에러를 발생시킨다. 
	 
이러한 간단함과는 별개로, arrow function과 일반 function 의 눈에띄는 차이점은 없다. 예를 들면, typeof와 instanceof 는 아래와 같이 사용할 수 있다.

    > typeof () => {}
    'function'
    
    > () => {} instanceof Function
    true


원문 : http://www.2ality.com/2012/04/arrow-functions.html