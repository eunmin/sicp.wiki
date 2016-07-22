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