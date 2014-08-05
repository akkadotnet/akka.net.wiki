# Getting started with Akka.NET

This tutorial is intended to give an introduction to using Akka.NET by creating a simple greeter actor using C#.

## Create a new Console Application

Start visual studio and create a new C# Console Application.

## Install Akka.NET

Open up the Package Manager Console and type:
```
PM> Install-Package Akka
```

## Add the relevant using statements

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

//Add these two lines
using Akka;
using Akka.Actor;

namespace ConsoleApplication11
{
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

## Write your first Actor

