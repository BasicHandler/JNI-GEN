# JNI-GEN
CLI JNI hooks to bridge and integrate Rust crates seamlessly to Android 

# THE MODEL 


When developing a tool for generating JNI code for Android ABIs within a framework that shifted to Rust for it's applied safety in memory management  we had to make a model to extend these features to the JNI effectively. 
These options are focused on minimizing the substantial overhead of crossing the managed-to-native boundary, ensuring memory safety across disparate heaps, and managing cross-platform type mapping.

1. Performance & Boundary Optimization

To minimize the cost of JNI transitions, a generation tool should support the following specialized annotations and flags:

-CriticalNative: Used for performance-critical native methods that do not need to access Java objects or throw exceptions. It eliminates the overhead of tracking the calling thread and pinning the stack, but prevents garbage collection from suspending the thread.

-FastNative: Similar to -CriticalNative, but allows access to the managed heap and managed code calls. It provides faster internal transitions than standard JNI calls.

Method and Field ID Caching: 
The tool should automatically generate static logic to cache jmethodID and jfieldID during the class initialization phase (JNI_OnLoad) rather than looking them up during every call.
RegisterNatives() Over Naming Conventions: Prefer using RegisterNatives to explicitly bind methods rather than relying on standard JNI symbol mangling (e.g., Java_com_package_Class_method). This improves library load time and slightly enhances performance. 

2. Memory Management & Object Lifetimes

Because C++ and Java use different memory management models (manual vs. garbage collected), THE tool must handle the following:

Global vs. Local Reference Management:

Local Reference Cleanup: The tool should automatically handle DeleteLocalRef calls, especially in loops, to prevent overflowing the JNI local reference table (usually limited to 512 entries).

Persistent State: For native objects that must persist across calls, the tool should generate logic to wrap them in GlobalRef and store the pointer in a Java long field.

Pinning vs. Copying Flags: For array transfers, use GetPrimitiveArrayCritical to "pin" memory and avoid expensive copies, provided the code is short-lived and non-blocking.

Modified UTF-8 Handling: Use explicit flags when UTF-8 is not to be used or change the internal logic and print an output to the debug logs when this should happen to ensure string conversions use Modified UTF-8, as standard NewStringUTF expects this specific format. 

3. ABI & Cross-Compilation Targets

As expcted, a robust tool must account for diverse Android hardware targets by exposing specific ABI flags:

ANDROID_ABI Support: The tool must support generation in general for all major Android ABIs (armeabi-v7a, arm64-v8a, x86, and x86_64) but also in particular when generating JNI hooks on files or folders.  
--abi-targets={arm64-v8a,armeabi-v7a,x86,x86_64}
As mentioned this specifies the target Android ABIs. The tool generates architecture-specific optimizations such as NEON intrinsics for ARM or SSE for x86.

Architecture-Specific Intrinsics:

Related flags:

NEON/VFP Support: 

-mfloat-abi=softfp and -mfpu=neon 
For ARMv7 devices to optimize mathematical heavy lifting.

Position Independent Code:

-fPIC and -fPIE 
Necessary for building shared libraries and executables that function across different memory addresses in Android. 

4. Mapping and Type Safety

To ensure correct data flow between languages:

Primitive Mapping: Automated mapping of Java primitives to their native counterparts (e.g., jint to int32_t, jlong to int64_t) to avoid precision loss or sign errors.
Exception Propagation: 
-ExceptionCheck and -ExceptionDescribe 
To automatically insert ExceptionCheck and ExceptionDescribe calls after JNI environment operations, as pending exceptions can lead to crashes if not cleared before the next JNI call.

