### Can't @state(CircuitString) in Smart contract

```
     TypeError: Cannot set properties of undefined (setting 'isSome')

      63 |     super.init();
      64 |     let x = CircuitString.fromString("MYTOKEN");
    > 65 |     this.p.set(new Point({ x: x, y: Field("1") }));
         |            ^
      66 |   }
      67 |   

```