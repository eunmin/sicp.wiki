책은 Scheme으로 설명하고 있는데요. Clojure와 다른 부분들은 여기에 계속 남기겠습니다.

### 이름 붙이는 법

#### 일반 값
- Scheme
```scheme
(define size 2)
```
- Clojure
```clojure
(def size 2)
```

#### 프로시저 값
- Scheme
```scheme
(define (square x) (* x x))
```
- Clojure
```clojure
(defn square [x] (* x x))
```

### 조건문 사용

#### cond

클로저가 괄호가 하나 적다.

- Scheme
```scheme
(cond
  ((< n 0) "negative")
  ((> n 0) "positive")
  (else "zero"))
```

- Clojure
```clojure
(cond
  (< n 0) "negative"
  (> n 0) "positive"
  :else "zero")
```

### 재귀 함수

재귀 함수 사용 할 때 스택 소모를 막기 위해 꼬리 재귀 최적화를 수행하는 `recur`를 사용하면 됩니다.

```clojure
(defn sqrt-iter [guess x]
      (if (good-enough guess x)
        guess
        (sqrt-iter (improve guess x) x)))
```

위 재귀 함수는 아래 처럼 `recur`를 사용한 것과 같습니다. 아래 처럼 사용해야 꼬리 최적화를 합니다.

```clojure
(defn sqrt-iter [guess x]
      (if (good-enough guess x)
        guess
        (recur (improve guess x) x)))
```