# bedrocksflags
No bullshit flags to start high-load minecraft servers on GraalVM.
Makes the realistic improvements that can be made to Minecraft server garbage collection and overall speed without cramming in loads of useless junk.

Requires Java 25.

`--add-modules=jdk.incubator.vector -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+UseZGC -XX:-ZProactive -XX:SoftMaxHeapSize=3072M -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:NmethodSweepActivity=1 -XX:+EagerJVMCI -XX:+UseStringDeduplication -XX:+UseCompactObjectHeaders -Djdk.graal.CompilerConfiguration=enterprise -Djdk.graal.UsePriorityInlining=true -Djdk.graal.TuneInlinerExploration=1 -Djdk.graal.Vectorization=true -Djdk.graal.VectorizeSIMD=true -Djdk.graal.VectorizeHashes=true -Djdk.graal.EnterprisePartialUnroll=true`
