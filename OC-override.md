重写方法

在面向对象语言中，重写方法是一个普通的任务。大多数时候，是通过子类，一个确立已久的技术。子类化，在子类中执行这个方法，当必要的时候实例化这个子类并且这个子类使用重写的方法。

有时候，需要重写方法在那些你不能控制实例化的对象中。子类化不能满足这种情况，因为你不能在子类进行实例化。你的重写在这儿，捻动拇指，完成不了任何事情。



Posing

Posing 是一个有趣的技术，但是，可惜，现在淘汰了，自从Apple 不在新的（64位的iPhone）Objective-C runtime上支持它。 有了posing，子类化，然后pose 这个子类当作它的父类。这个runtime 做了一些神奇并且突然这个子类被用到了每个地方，然后重写方法变得重新起作用了。自动不再支持，我就不再深入研究了。



Categories

使用一个分类，你可以简单地在一个存在的类中重写一个方法：

```objective-c
@implementation NSView (MyOverride)

-(void)drawRect:(NSRect)r    
{
    // this runs instead of the normal -[NSView drawRect:]
    [[NSColor blueColor] set];
    NSRectFill(r);
}
@end    
```

然而，如果你想要重写一个方法执行在一个这个类的父类的话这个才真正工作。当想要重写的类存在问题，使用一个分类来执行重写有两个问题：

1、通过调用原来的执行方法是重要的，这个新的执行替换了原有的，原有的单纯的丢失了。多数的重写想要添加功能而不是完全替换，但是这对分类来说不可能。

2、讨论的类也可以执行在一个分类讨论的方法，但是当两个类包含的方法名相同的时候 runtime 不保证哪个执行“获胜”。 ——— 这里既指两个分类起了相同的方法名，也可以是父类和分类有了相同的代理回调方法。



Swizzling

使用一个叫做swizzling的方法，可以从一个分类中替换一个存在方法而不需要确定谁“胜利”，并且同时维持调用老方法的能力。这个关键是给重写一个不同的方法名，然后使用runtime的函数交换它们。

首先执行一个不同名字的重写方法：

```objective-c
@implementation NSView (MyOverride)
-(void)override_drawRect:(NSRect)r
{
    // call through to the original,really
    [self override_drawRect:r];
    
    [[NScolor blueColor] set];
    NSRectFill(r);
}
@end
```

注意通过调用相同的方法名来调用原来的方法，这看起来有点像递归循环。这个确实起作用了因为这个方法被原来执行交换了。在runtime，这个方法的调用 override_drawRect: 确实是原有的！

为了交换这个方法，需要一点代码来移入新的执行以及移出老的执行：

```objective-c
void MethodSwizzle(Class c, SEL origSEL, SEL overrideSEL)
{
    Method origMethod = class_getInstanceMethod(c, origSEL);
    Method overrideMethod = class_getInstanceMethod(c, overriderSEL);
```

为了完全的通用，这个代码可以处理两个事情，首先当这个方法被重写的时候是不会在分类里执行，而是在一个父类。第二个事情是当这个有争议的方法确实存在这个类本身。这两种情况处理有点不同。

对于近存在父类，第一步要做的是对这个类添加一个新的方法，使用重写的作为执行。一旦完成，然后这个重写的方法替换了原有的。

添加写的方法的步骤也两次检查是否真正的代替。如果方法真的存在，runtime的函数 class_addMethod 将会失败，所以可以被用来检查：

```objective-c
	if(class_addMethod(c, origSEL, method_getImplementation(overrideMethod), method_getTypeEncoding(overrideMethod)))
    {
```

如果添加成功，然后用原来的方法替换重写的方法，完成（概念的）交换：

```objective-c
	class_replaceMethod(c, overrideSEL, method_getImplementation(origMethod), method_getTypeEncoding(origMethod));
	}
```

如果添加失败，然后它的第二个事情；两个方法存在有争议的类。对这种情况，runtime 提供了一个手动的函数调用方法method_exchangeImplementations 用来交换两个方法的位置：

```objective-c
else
{
    method_exchangeImplementations(origMethod, overrideMethod);
}
}
```

注意到method_exchangeImplementations 调用仅仅是用了已经获取代码的两个两个方法，你也许惊讶为什么它不能直接的并且条多所有讨厌的中间事物。

原因是代码需要两种情况是因为class_getInstanceMethod  确实将返回执行所在的父类的方法。替换了那个执行将替换到错误的类里。

参看一个具体的例子，图像替换 -[NSView description].如果NSView 不执行description（这是可能的）然后你将会获取 NSObject 的方法。 如果你调用了 关于那个方法的method_exchangeImpementations，你将用你的代码替换 NSObject 的-description，那不是你想要的！

（当那种情况，一个简单的子类方法将工作的很好，所以这个代码不是必须的。问题是你不能明确这个重写类的方法是来自它的父类还是不是，这样甚至会改变一个来自OS发送到另一个，所以你不得不确保这个类可以执行这个方法本身，并且写的代码可以处理这种情况。）

最后仅仅需要确保在工程创建的时候这个代码确实获得调用。这个可以简单的通过对MyOverrider 分类添加一个+load 方法：

```objective-c
+(void)load
{
    MethodSwizzle(self, @selector(drawRect:), @selector(override_drawRect));
}
```

这个方法简而言之就是 在老的方法中执行新的方法，在新的方法中执行老的方法。


Direct Override

这个有确实有点复杂。这个swizzling 的概念有一点古怪，并且特别是痛殴原来的执行调用的方法有点曲解意思。它是一个相当标准的技术，但是我要推荐一个更简单的方法，同时更好理解和更易执行。

它证明没有必要保持原来方法的method-ness。这个动态的分发相关的[self override_drawRect:r] 完全没有必要。我们想要在开始的时候立马知道那个执行的。

不同于移动原来的方法到一个新的方法，仅仅移动它的执行到一个全局函数指针：

```objective-c
	void (*gOrigDrawRect)(id, SEL, NSRect);
```

然后在+load中你可以填充原来的只从到全局指针里:

```objective-c
+（void）load
{
    Method origMethod = class_getInstanceMethod(self, @selector(drawRect:));
	gOrigDrawRect = (void *)method_getImplementation(origMethod);
```


(对于这些事情我喜欢造成void *，因为这是一个相对简单的类型相比较long，奇怪的函数指针类型，并且由于C的神奇，这个void*获得了正确的指针类型的涵盖。)

接下来，替换原来的方法。像以前，关心两个事情，所以首先添加方法，然后如果存在一个替换存在的一个：

```objective-c
 if(!class_addMethod(self, @selector(drawRect:), (IMP)OverrideDrawRect,
   method_getTypeEncoding(origMethod)))
   method_setImplementation(origMethod, (IMP)OverrideDrawRect);
}
```

最终，执行这个override。不像以前，这是一个新的函数，不是一个方法：
```objective-c
static void OverrideDrawRect(NSView *self, SEL _cmd, NSRect r)
{
   gOrigDrawRect(self, _cmd, r);
   [[NSColor blueColor] set];
   NSRectFill(r);
}
```
有点粗糙，当时，但是它更简单和容易学习。

这个方法简而言之：全局保留老的执行，把老的方法替换成新的方法，在新方法中直接执行新的执行。

The Obligatory Warning(强制警告)
你不拥有在类上重写方法是一件危险的事情。通过打破讨论类的假定你的重写可能引起问题。如果可能的话避免它。如果你必须这么做，编写重写要格外小心。

总结
现在知道了在OC上所有方法重写的范围，包括一个在其他地方没讨论的编译。使用这个力量做好事，而不是作恶。


Psyl at 2010-01-29 20:11:43:
当在分类或仅在父类执行这个方法，没有必要用两个分开代码。
runtime的函数 class_replaceMethod() 会处理，如果这个方法定义在分类中，然后替换被执行了，如果定义在一个父类然后这个函数把这个方法添加到分类中。所以仅仅需要检索“老的”执行（它可能在父类中执行）并且调用替换函数。
mikeash at 2010-01-29 20:36:08:
欧真棒，我确实忘了函数的这方面，并且它返回老的执行。所以直接重写的+load方法可以简写如下：
```objective-c
    Method origMethod = class_getInstanceMethod(self, @selector(drawRect:));
    gOrigDrawRect =(void *)class_replaceMethod(self, @selector(drawRect:), (IMP)OverrideDrawRect, method_getTypeEncoding(origMethod))
```

Whitney Young at 2010-01-29 21:00:59:
一个有趣的地方是swizzling的方法在NSResponder下列方法中失败：

mouseEntered:
mouseExited:
mouseMoved:

如果我记得没错，这些方法使用一个IMP，用来决定在_cmd问题上依据是什么。然而，当swizzle，传递override_mouseEntered 结束：作为_cmd 而不是已知的一个处理的值。

既然传递的_cmd 正确，直接重写不用改遭受这样的问题。

mikeash at 2010-01-29 22:24:08:
我琢磨了给原来的方法错误的_cmd的潜在问题，但是还没实际遇到一个发生的地方，有趣！




































