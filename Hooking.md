# Hooking
A hook is a general idea of diverting control flow of some function to some function you maintain. In exlaunch, this is provided in 3 distinct utilities. Hooks are in two parts, declaration and installation. The declaration defines the class name for the hook and the function for it's callback. Then, one of it's `Install` functions must be called at runtime to apply the hook.

## Replacement
A replacement hook permanently replaces a given function with a call to yours. The arguments for the function are passed to your callback and you match the same arguments so you can use them.

The following code defines a replacement hook with the name `HookClass`:
```cpp
HOOK_DEFINE_REPLACE(HookClass) {
    static int Callback(int arg1, int arg2) {
        return arg1 + arg2;
    }
};
```
This kind of hook must be applied at the start of the function to preserve the ABI.
To specify where to apply this hook, there's the following options:
* `HookClass::InstallAtOffset(0x420420);` hooks at offset `0x420420` in the `main` executable.
* `HookClass::InstallAtPtr(calculated_address);` hooks at the specified absolute address.
* `HookClass::InstallAtFuncPtr(nn::oe::SetCopyrightVisibility)` hooks at the provided function pointer. The `Callback` function is typechecked to ensure this argument matches to preserve ABI.

The `Install` functions here can be called multiple times, if you wanted to hook many functions to call a single callback.

## Trampoline
A trampoline function is similar to the previous one, but the original function is preserved if you want to call it on your own.

The following code defines a trampoline hook with the name `HookClass`:
```cpp
HOOK_DEFINE_TRAMPOLINE(HookClass) {
    static int Callback(int arg1, int arg2) {
        return Orig(4, 20) + 6 + 9;
    }
};
```
`Orig` serves as the original function to call. It can be called in any context under whatever condition you'd like.

This hook class has the same `Install` functions as the previous hook and works in the same way. Unlike the previous hook though, calling `Install` multiple times doesn't make much logical sense. It can be done, although the `Orig` will point to whatever the original of whatever function was hooked last, and the other originals will be effectively lost unless manually copied elsewhere. Ideally, use multiple declarations instead.

## Inline
This hook is fairly different from the other two. This can be applied in any point of a function. Instead of your callback's arguments matching the hooked function, there is only one argument allowed and that's for the `exl::hook::InlineCtx*`. This allows for reading and writing of the registers in use by the caller.

The following clode defines an inline hook with the name `HookClass`:
```cpp
HOOK_DEFINE_INLINE(HookClass) {
    static void Callback(exl::hook::InlineCtx* ctx) {
        char buf[100];
        for(int i = 0; i < 29; i++) {
            LOG("X%d: %lx", i, ctx->X[i]);
        }
        LOG("FP: %lx", ctx->X[29]);
        LOG("LR: %lx", ctx->X[30]);
    }
};
```

To specify where to apply this hook, there's the following options:
* `HookClass::InstallAtOffset(0x420420);` hooks at offset `0x420420` in the `main` executable.
* `HookClass::InstallAtPtr(calculated_address);` hooks at the specified absolute address.