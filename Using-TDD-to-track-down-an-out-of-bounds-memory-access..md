Here are the steps required to build the borked version with an out-of-bounds memory access.  The commit prior to the one with the fix is `8a71b5860d30eb97daa2bd9db62a73578c7b6b79`.  The fix is in `b6ab48138ce3e8a5f56072b5134de1f067053201`:

```diff
% git show b6ab48138ce3e8a5f56072b5134de1f067053201
commit b6ab48138ce3e8a5f56072b5134de1f067053201 (HEAD)
Author: Trent Nelson <trent@trent.me>
Date:   Mon Nov 4 10:38:27 2019 -0800

    Fix out-of-bounds memory reference.

diff --git a/src/PerfectHash/Graph.c b/src/PerfectHash/Graph.c
index 94b79fc..9ce7683 100644
--- a/src/PerfectHash/Graph.c
+++ b/src/PerfectHash/Graph.c
@@ -734,14 +734,19 @@ Return Value:
         Count = 0;
         IsLastCacheLine = (CacheLineIndex == NumberOfCacheLines - 1);

+        //
+        // Point at the first element in this cache line.
+        //
+
+        Assigned = (PASSIGNED)(AssignedCacheLine[CacheLineIndex]);
+
         //
         // For each cache line, enumerate over each individual element, and,
         // if it is not NULL, increment the local count and total count.
         //

         for (Index = 0; Index < NUM_ASSIGNED_PER_CACHE_LINE; Index++) {
-            Assigned = AssignedCacheLine[Index];
-            if (*Assigned) {
+            if (*Assigned++) {
                 Count++;
                 Coverage->TotalNumberOfAssigned++;
             }
@@ -750,12 +755,6 @@ Return Value:
         ASSERT(Count >= 0 && Count <= 16);
         Coverage->NumberOfAssignedPerCacheLineCounts[Count]++;

-        //
-        // Advance the cache line pointer.
-        //
-
-        AssignedCacheLine++;
-
         //
         // Increment the empty or used counters depending on whether or not
         // any assigned elements were detected.
```

In a Visual Studio developer console:
```console
cd /d c:\src
git clone https://github.com/tpn/perfecthash ph-tdd-before
cd ph-tdd-before
git checkout 8a71b5860d30eb97daa2bd9db62a73578c7b6b79

cd ..
git clone ph-tdd-before ph-tdd-after
cd ph-tdd-after
git checkout b6ab48138ce3e8a5f56072b5134de1f067053201

cd ..
cd ph-tdd-before\src
```

If you have an AVX2 CPU, you'll need to apply the following patch to ensure the non-AVX2 code (which is where the bug is) gets executed:

```diff
diff --git a/src/PerfectHash/Graph.c b/src/PerfectHash/Graph.c
index 94b79fc..762bb58 100644
--- a/src/PerfectHash/Graph.c
+++ b/src/PerfectHash/Graph.c
@@ -91,10 +91,12 @@ Return Value:
     //

     Rtl = Graph->Rtl;
+#if 0
     if (Rtl->CpuFeatures.AVX2 != FALSE) {
         Graph->Vtbl->CalculateAssignedMemoryCoverage =
             GraphCalculateAssignedMemoryCoverage_AVX2;
     }
+#endif

     //
     // We're done!  Indicate success and finish up.
```

Build the debug version:
```
msbuild /nologo /m /t:Rebuild /p:Configuration=Debug;Platform=x64
```

The bug actually manifests as silent memory corruption.  We can leverage `gflags.exe` to force the bug to manifest as an access violation, which is required to generate the crash.  Via Administrator:

```
gflags.exe -i PerfectHashBulkCreate.exe +hpa
```

Open Windbg Preview as Administrator, go to *Launch Executable (Advanced)*, and configure things as follows:
![image](https://user-images.githubusercontent.com/629986/213001074-07279deb-9846-482e-a669-23942fad0106.png)

The executable: `c:\src\ph-tdd-before\src\x64\Debug\PerfectHashBulkCreate.exe`

The command line: `c:\src\perfecthash-keys\sys32 c:\temp\ph\tdd-before Chm01 RotateMultiplyXorRotate And 1 --FindBestGraph --BestCoverageType=HighestNumberOfEmptyCacheLines --BestCoverageAttempts=10 --AttemptsBeforeTableResize=100000000 --NoFileIo --MaxNumberOfTableResizes=0 --IgnorePreviousTableSize`

Start directory isn't important, set it to anything you like.

Select *[x] Record with Time Travel Debugging*, then press *Configure and Record*, and enter a save location.

Then, press Record.
