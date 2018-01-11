NyanCat 의 기본 기능인 Logger의 경우, NyanCat 클래스의 정적 메서드로서 사용됩니다.

일반 Log 클래스와 같이 {i, v, d, w, e} 메서드로 나뉘어져 있으며, 각 메서드들은 아래의 오버로드를 모두 포함합니다.

* NyanCat.d(String): 단순 메세지 표시
  * ```NyanCat.d("Sample Message!");```
* NyanCat.d(String, Object): Formatting 메세지 표시
  * ```NyanCat.d("1 + 2 = %s", 1 + 2);```
* NyanCat.d(Throwable, String, Object): Throwable 객체와 메세지 표시
  * ```NyanCat.d(exception, "Exception", null);```
* NyanCat.d(List): List 내부에 있는 각 요소들에 대해 표시
  * ```NyanCat.d(list);```
* NyanCat.d(CharSequence, List): List 내부에 있는 각 요소들에 대한 ```toString``` 표시, 구분자 변경 가능
  * ```NyanCat.d(",", list);```
* NyanCat.d(Object): 파라미터로 온 객체의 ```toString()``` 표시
  * ```NyanCat.d(1);```
* NyanCat.d(Map): Map 내부에 있는 각 요소에 대해 표시
  * ```NyanCat.d(map);```
* NyanCat.d(CharSequence, Map): Map 내부에 있는 각 요소들에 대한 ```toString``` 표시, 구분자 변경 가능
  * ```NyanCat.d(",", map);```
* NyanCat.d(Bundle): Bundle 내부에 있는 각 요소에 대해 표시
  * ```NyanCat.d(bundle);```
* NyanCat.d(CharSequence, Bundle): Bundle 내부에 있는 각 요소들에 대한 ```toString``` 표시, 구분자 변경 가능
  * ```NyanCat.d(",", bundle);```
* NyanCat.d(Intent): Intent 내부에 있는 각 요소에 대해 표시
  * ```NyanCat.d(intent);```
* NyanCat.d(CharSequence, Intent): Intent 내부에 있는 각 요소들에 대한 ```toString``` 표시, 구분자 변경 가능
  * ```NyanCat.d(",", intent);```

w, e의 경우 아래의 오버로드도 포함됩니다.

* NyanCat.w(Throwable): Throwable 객체 표시
  * ```NyanCat.w(exception);```