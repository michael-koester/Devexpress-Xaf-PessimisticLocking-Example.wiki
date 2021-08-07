# Devexpress XAF Pessimistic Locking Example



How to implement:
The implementation for persistent classes is fast and easy.
1. Add the PessimisticLocker.Module to your project.
1. Set **OptimisticLocking(false)** in your class
1. Use the **IPessimisticLocking** interface in your class
1. Implement the Id property in your class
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