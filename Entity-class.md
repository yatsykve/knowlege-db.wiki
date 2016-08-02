1. In JPA you can use [@PrePersist][1] and [@PreUpdate][2] annotation to annotate a method in your model (@Entity class) that will be called before persisting (`INSERT`) or updating (`UPDATE`).  
You can create an entity listener, and add [@EntityListeners][3] annotation to your models, like:  

    ```
    public class BusinessListener {
        @PrePersist
        public void businessUpdate(BusinessObject obj) {
            obj.setCreatedDate(new Date());
            ....
        }
        @PreUpdate
        public void businessUpdate(BusinessObject obj) {
            obj.setChangedDate(new Date());
            ....
        }
    }

    @EntityListeners(class=...BusinessListener)
    public class BusinessObject {
    }
    ```

    Or you could put methods in a base entity class and extend all your entities from it, like:

    ```
    public class BusinessObject {
        @PrePersist
        public void businessUpdate() {
            createdDate = new Date();
            ....
        }
        @PreUpdate
        public void businessUpdate() {
            changedDate = new Date();
            ....
        }
    }
    ```

    [Example](http://www.concretepage.com/java/jpa/jpa-entitylisteners-example-with-callbacks-prepersist-postpersist-postload-preupdate-postupdate-preremove-postremove)

  [1]: https://docs.oracle.com/javaee/7/api/javax/persistence/PrePersist.html
  [2]: https://docs.oracle.com/javaee/7/api/javax/persistence/PreUpdate.html
  [3]: https://docs.oracle.com/javaee/7/api/javax/persistence/EntityListeners.html

1. 