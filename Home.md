# Devexpress XAF Pessimistic Locking Example

The implementation for persistent classes is fast and easy.

![Pessimistic locking example](https://repository-images.githubusercontent.com/393750419/9aae4af4-f0c6-494c-8549-fd66b61fe30d)


How to implement:
1. Add the PessimisticLocker.Module to your project.
1. Set **OptimisticLocking(false)** in your class
1. Add the **IPessimisticLocking** interface to your class
1. Implement the **IPessimisticLocking.Id** property
1. Run your application

Examples:

```
    [OptimisticLocking(false)]
    public class Contact : BaseObject, IPessimisticLocking
    {
        public string Id => Oid.ToString();
        
        public Contact(Session session)
            : base(session)
        {
        }

        private string name;
        public string Name
        {
            get { return name; }
            set { SetPropertyValue(nameof(Name), ref name, value); }
        }
    }
     
    [OptimisticLocking(false)]
    public class Company : XPObject, IPessimisticLocking
    {
        public string Id => Oid.ToString();
        
        public Company(Session session)
            : base(session)
        {
        }

        private string name;
        public string Name
        {
            get { return name; }
            set { SetPropertyValue(nameof(Name), ref name, value); }
        }
    }
```