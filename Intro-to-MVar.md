# MVar

MVar is a concurrency tool implemented originally in [Haskell](http://chimera.labs.oreilly.com/books/1230000000929/ch07.html). This abstraction allows to synchronize values between threads, normal use cases involve a producer/consumer scenario.

The interface is really similar to the one found on the interface of [BlockingQueue](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/BlockingQueue.html), with a size of 1.

Example:

> Converting an Async Request Handler into a Sync one using MVar + Atom

```clojure
(defn ring-app [req]
  (let [finish-mvar (empty-mvar)
        value-atom  (atom nil)
  
  ;; callbacks of this subscribe are more than likely to be executed
  ;; in an async fashion (e.g. on a different thread)
  (rx/subscribe 
    (get-user-info-observable (get-in req [:params :user_id]))
    #(reset! value-atom %)
    #(put-mvar finish-mvar %) 
    ;; ^ put-mvar blocks thread if the mvar is not empty
    #(put-mvar finish-mvar nil))
  (if-let [exception (take-mvar finish)]
    ;; ^ take-mvar blocks if there is no value put in the mvar
    {:status 500 :body (.getMessage exception) :headers {}}
    ;; else
    {:status 200 :body (serialize-user-info @value-atom) :headers {}}))
```


    


)    
```
