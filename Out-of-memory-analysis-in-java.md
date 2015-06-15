## Overview
This page presents techniques and tools for tracking down memory leaks in Java.
A typical memory leak in Java are actually not leaks in the traditional sense where memory is lost, having no way to refer to it. Leaks in Java are simply objects that are kept alive due to an unexpected reference to the object. A common example of a leak is in the area of collection management. Let's say an object was added to a collection but there is a hole in the removal process that allows the object to be forgotten and left in the collection forever. Take a look at the pseudo code below, do you see how object x could be leaked?
`foo() {`
    `X x = new X();`
    `this.someCollection.add(x);`
    `this.doSomeWork(x);`
    `this.someCollection.delete(x);`
`}`
What happens if there was an exception inside doSomeWork()? The delete() line would not be executed leading to a leak.
Like most bugs, your chances of success in locating a leak is highly dependent on the reproducibility with the added criteria of how many iterations it takes to get to a noticeable memory growth. A worst case example would be a very slow memory growth, say sporadic growth of 1 per iteration. In a very good case, you would see a steady build up of your custom object type which happens to takes up many megabytes each (for example, an image handler which could be holding many megabytes of data would be easy to spot).
http://www.oracle.com/technetwork/java/javase/memleaks-137499.html for the more complete list of tools and techniques for investigating memory leaks.
## Heap Dump
The first step is to get a heap dump. This can be generated while the JVM is running or when the JVM runs out of memory and is in the process of exiting.
Enabling Heap Dump on Out of Memory Exception
The the following JVM flag enables it to generate heap dump on out of memory.
-XX:+HeapDumpOnOutOfMemoryError
For example:
java -XX:+HeapDumpOnOutOfMemoryError ConsumeHeap
On Demand Heap Dump
If you're in a production situation, and you cannot stop and start the service you can run the following command to generate the dump without being too intrusive.
jmap -dump:live,format=b,file=mydeapdump.bin <pid>
Where <pid> is the process ID for the JVM you're diagnosing.
Note that the file will be large so make sure you have ample space (approximately 3rd of the process size).
Also, it will have some impact on the system's performance so use your judgement on whether to run this on your production system.
jmap is a part of the JDK (1.5 and higher and it does not exist for the Windows platform). If your production environment only has a JRE you can simply copy over the jmap excutable from the JDK of the same version.
JVM 1.5 update 13 and below
HeapDumpOnOutOfMemoryError feature was introduced in 1.4.2 update 12, 5.0 (1.5.0) update 7.
The following java option generate a heap dump in the older versions:
-agentlib:hprof=heap=dump,format=b
Unforunately, the resulting heap dump seem to be missing useful information. I've tried using it on a test program that forces an out of memory exception but it doesn't capture the objects that's eating up all the memory.
When I tried the following command to just generate the histogram, it does show the objects.
-agentlib:hprof=heap=sites
## Analysis
Now let's take the dump file and analyze it. The initial goal is to find a set of classes that has either consumed most of the memory or in the case of on demand dumps, showing signs of unbounded growth. With the set of suspect classes in hand, you can use tools like jhat or Memory Analyzer or simply perform global string searches to out who holds references to those classes. Then analyze those classes and determine whether those classes should be holding references. If those classes are justified in holding references then repeat the process against those classes, asking who's holding references to them and should they be holding them, basically climbing up the chain of references.
## Historgram
Histograms is a report based around class types. For each class type, it shows the number of instances and the total amount of memory they are taking up.
This report will be helpful if you are familiar with the object types and their usage pattern. For example, let's say you notice many instances of a manager type when you know that it is of a singleton type.
Even if you are not familiar with the object types, you can also gain great clues by simply looking at the highest number of instances and or memory taken up by a type. Unfortunately, in most cases, generic java objects like strings and integers will be topping the charts which aren't very helpful.
You can also watch for growth rates of object types by calculating the change between heap dump snapshots. Basically, you would prime the application by running the application through the use case that is causing the leak, let the system sit idle for a while to let the garbage collector to do its thing, get a dump using jmap, run through the use case again, idle it again, then take another dump. Compare the two histograms from the two dumps and see what has changed.
### jmap
jmap is best used on production systems to get a live histogram. Otherwise, I suggest getting the dump, copy out the dump file to your personal system then perform analysis tasks.
Syntax: jmap -histo:live <pid>
pid is the process ID of the java process.
Here's a sample jmap dump:
$ jmap -histo:live 66374
 num     #instances         #bytes  class name
----------------------------------------------
   1:         65821        4792344  [C
   2:         28680        4212736  <constMethodKlass>
   3:         28680        3907888  <methodKlass>
   4:          2873        3099696  <constantPoolKlass>
   5:         51464        2795680  <symbolKlass>
   6:         66686        2133952  java.lang.String
   7:          2873        2089280  <instanceKlassKlass>
   8:          2330        1750832  <constantPoolCacheKlass>
   9:         71236        1709664  java.util.LinkedList$Entry
  10:         38041        1217312  java.util.HashMap$Entry
  11:          8558         762672  [Ljava.util.HashMap$Entry;
  12:          4662         693936  [B
  13:          1051         505632  <methodDataKlass>
  14:         21013         504312  java.util.LinkedList
  15:          9695         415896  [Ljava.lang.Object;
  16:          8869         354760  java.util.LinkedHashMap$Entry


### JVM Explorer
JVM Explorer is an eclipse plug-in. It has lot of interesting features for monitoring an active JVM. One interesting feature related to this topic is the histogram snapshotting capability. It basically does the diffing for you. When you click the clear delta button on the upper right corner, the Delta column is reset to 0 and changes from that point is shown.
Download and installation instructions:
http://www.jvmmonitor.org/download/index.html
Software > Out Of Memory > Screen_Shot_2012-12-04_at_10.47.08_AM.png
Memory Analyzer
Memory Analyzer is a standalone dump analysis tool. It starts by opening a dump file (.bin or .hprof).
Download and documentation can be found here: http://www.eclipse.org/mat/
Sample histogram from Memory Analyzer:
Software > Out Of Memory > Screen_Shot_2012-11-30_at_4.09.33_PM.png
Reference Traversal
If histogram does does not reveal any clues about a leak, you'll have to hunker down start walking through the maze of references. You'll constantly be asking "who has a reference to this object", back tracking through the maze of references, looking for that one unexpected reference.
### jhat
jhat is a standalone analysis tool that takes a dump file and presents its content through a web browser. You'll provide a port number in the command line for it to open up a http server. You'll then browse to the localhost on that port to access the dump's content.
In my opinion, there's little reason to use this tool when there is the Memory Analyzer. It is "light" in that it is only few megs vs few hundred megs for Memory Analyzer. Otherwise, I see no reason to use this tool.
Memory Analyzer
Memory Analyzer I believe is the best tool for tracking down leaks. In fact, one of its core feature is simply to detect possible leaks. Here's how this worked for me in a recent memory leak bug.
Start with a dump file that you've built up some noticeable amount of leak. In this case, I was dealing with a leak inside the station. It was quite easy to reproduce the issue. Steps are as follows:
1. Submit a count job (product)
2. Log on to a count job supported station and start the count job
2. When the job and pod comes to the station, click the logout button and confirm aborting the job.
3. Log back in and start the same job, then log out again. 
4. Repeated this 20 times.
Use jmap to generate a dump file.
Load the dump file in to Memory Analyzer.
Choose the memory leak report option.
Open up the overview and it highlights the possible leaks.
Software > Out Of Memory > Screen_Shot_2012-11-30_at_4.44.56_PM.png
Note that it shows the 20 count job objects that's held by the StationJobManager object.
At this point, I went back to the code and debugged through the StationJobManager object and found the "list" container that happens to keep a growing list of count jobs.  The bug was that there was no code to clear out the list of DenyJobListener objects.
I simply fixed the leak by clearing out that list in the reset method that's responsible for clearing out all containers managed by the StationJobManager.