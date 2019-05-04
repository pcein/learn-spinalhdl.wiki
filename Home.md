Welcome to the learn-spinalhdl wiki!
# Scala Crash Course!

## Hello, world
```
object Hello {
    def main(args: Array[String]): Unit = {
            println("Hello, world")
    }
}
```

## Operators
### Postfix
```
import scala.language.postfixOps
object Operators1 {
    def main(args: Array[String]): Unit = {
            val msg = "Hello,world"
            val newmsg = msg.toUpperCase
            // Without the import, the next line will give
            // a warning. This notation is not encouraged, but
            // Spinal code seems to be using it liberally.
            val newmsg2 = (msg toUpperCase)
            println("newmsg = "+ newmsg)
            println("newmsg2 = " + newmsg2)
    }
}
```

### Infix
```
// Infix operators

object Operators2 {
    def main(args: Array[String]): Unit = {
            println(1 + 2)
            println(1.+(2))
            val x = "abc def ijk".split(" ")    
            val y = "abc def ijk" split " "

            for (item <- x) {
                println(item)
            }

            for (item <- y) {
                println(item)
            }

    }
}
```