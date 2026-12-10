Challenge sourced from https://crackmes.one/crackme/6b0d2066c0ad374eab081cdb

Information is accurate at the time of publishing, ie 10 Dec 2026


FLAG: CMO{Correct!} (dont ask me why ask the author)

We are given a program which checks your input if it is correct.

When run, something along these lines happens:

```
wine best_crackme.exe 
hi? its crackme for improve ur decryption skill
write down ur guess: test etst

#ZD
```

Let us open the program in a decomp, and in my case its Binary Ninja.

```
140001290    int64_t main()

1400012aa        void var_158
1400012aa        int64_t rax_1 = __security_cookie ^ &var_158
1400012b4        int128_t input = zx.o(0)
1400012bb        void* temp = nullptr
1400012bf        int64_t var_c0 = 0xf
1400012c7        input.b = 0
1400012d9        sub_140001b10(std::cout, "hi? its crackme for improve ur decryption skill\n")
1400012e3        Sleep(dwMilliseconds: 0x3e8)
1400012f7        sub_140001b10(std::cout, "write down ur guess: ")
140001307        sub_140001ce0(std::cin, &input)
14000131a        std::ostream::operator<<(this: std::cout, sub_140001ee0)
140001338        uint32_t var_128 = (_mm_cvtepi32_ps(temp.d s/ 3 * 2)).d
14000133e        int128_t* input1 = &input
140001342        int128_t* input2 = input.q
140001342        
14000134e        if (var_c0 u> 0xf)
14000134e            input1 = input2
14000134e        
140001356        int64_t var = temp + input1
140001359        int128_t* input2_1 = &input
140001359        
140001361        if (var_c0 u> 0xf)
140001361            input2_1 = input2
140001361        
140001368        int128_t var_120
140001368        __builtin_memset(dest: &var_120, ch: 0, count: 0x18)
140001373        void* temp_2 = var - input2_1
```

This is the first section of the main() function. Binary ninja has failed to distinguish 

```
1400012b4        int128_t input = zx.o(0)
1400012bb        void* temp = nullptr
1400012bf        int64_t var_c0 = 0xf
```

By MSVC std::string convention, 

Offset 0x00 stores the characters for short string, or pointers for longer string.
Offset 0x10 stores current length
Offset 0x18 stores capacity.

Hence, we can derive that "temp" will store length of input.

Let us progress into the decomp.



```
1400015d7            if (count != buffer2_1 + 8 - buffer2)
1400015d7            {
140001680            FAILURE:
140001680                int64_t i_1 = 0
140001683                int64_t r8_6 = var_f0:8.q
140001688                char* rcx_25 = var_f0.q
140001688                
140001690                if (r8_6 != rcx_25)
140001690                {
1400016da                    do
1400016da                    {
1400016a0                        int128_t* r8_7 = &input
1400016a0                        
1400016a9                        if (var_c0 u> 0xf)
1400016a9                            r8_7 = input.q
1400016a9                        
1400016c0                        rcx_25[i_1] ^= *(r8_7 + modu.dp.q(0:i_1, temp))
1400016c4                        i_1 += 1
1400016c7                        r8_6 = var_f0:8.q
1400016cf                        rcx_25 = var_f0.q
1400016da                    } while (i_1 u< r8_6 - rcx_25)
140001690                }
140001690                
1400016e3                sub_140001f20(&var_58, rcx_25, r8_6)
1400016e9                wchar16* rdx_19 = &var_58
1400016e9                
1400016f2                if (var_40 u> 0xf)
1400016f2                    rdx_19 = var_58.q
1400016f2                
140001711                std::ostream::operator<<(this: sub_140002160(std::cout, rdx_19, var_48), 
140001711                    sub_140001ee0)
1400015d7            }
1400015d7            else
1400015d7            {
1400015e4                if (memcmp(buffer1, buffer2, count) != 0)
1400015e4                    goto FAILURE

```


Now, there are 2 checks that decide if it passes. The first check verifies length: it must equal 8. 

As a reminder, syntax of memcmp is int memcmp(const void *ptr1, const void *ptr2, size_t n);


Now, we need to investigate how our input is transformed, before we can determined the correct input.

```
140001338        uint32_t var_128 = (_mm_cvtepi32_ps(temp.d s/ 3 * 2)).d
14000133e        int128_t* input1 = &input
140001342        int128_t* input2 = input.q
140001342        
14000134e        if (var_c0 u> 0xf)
14000134e            input1 = input2
14000134e        
140001356        int64_t var = temp + input1
140001359        int128_t* input2_1 = &input
140001359        
140001361        if (var_c0 u> 0xf)
140001361            input2_1 = input2
140001361        
140001368        int128_t var_120
140001368        __builtin_memset(dest: &var_120, ch: 0, count: 0x18)
140001373        void* temp_2 = var - input2_1
140001373        
140001376        if (var == input2_1)
140001376            goto label_1400013f1
140001376        
140001385        if (temp_2 u> 0x7fffffffffffffff)
140001385        {
1400019d0            sub_140002530()
1400019d0            noreturn
140001385        }
140001385        
140001392        void* rax_6
140001392        
140001392        if (temp_2 u< 0x1000)
140001392        {
1400013c3            rax_6 = sub_1400025d0(temp_2)
1400013c8        label_1400013c8:
1400013c8            var_120.q = rax_6
1400013cd            var_120:8.q = rax_6
1400013d2            int64_t rbx_1 = rax_6 + temp_2
1400013d6            int64_t var_110_1 = rbx_1
1400013e4            memcpy(dest: rax_6, src: input2_1, count: temp_2.d)
1400013e9            var_120:8.q = rbx_1
1400013f1        label_1400013f1:
1400013f1            int128_t var_b8
1400013f1            __builtin_memset(dest: &var_b8, ch: 0, count: 0x18)
1400013ff            int32_t* rax_7 = sub_1400025d0(4)
140001404            var_b8.q = rax_7
140001412            *rax_7 = 0
140001414            var_b8:8.q = &rax_7[1]
140001420            *var_b8.q = var_128
140001422            int64_t i = 0
140001425            char* r10_1 = var_120.q
140001425            
14000142f            if (var_120:8.q != r10_1)
14000142f            {
14000146f                do
14000146f                {
140001444                    int64_t r8_1 = var_b8.q
140001458                    r10_1[i] ^= *(modu.dp.q(0:i, var_b8:8.q - r8_1) + r8_1)
14000145c                    i += 1
140001464                    r10_1 = var_120.q
14000146f                } while (i u< var_120:8.q - r10_1)
14000142f            }


```

(provided more than just the decrypt loop for clarity). Upon tracing backwards, we realise that r10_1 is just a copy of our input. It is xor-ed with r8_1, which is our length of our key, transformed:

```
140001338        uint32_t var_128 = (_mm_cvtepi32_ps(temp.d s/ 3 * 2)).d
```

Now, we have the decryption idea. Whats our target anyways?

let us just focus here:


```
140001585            int32_t var_130_2 = 0x30df6179
14000158d            int32_t var_12c_2 = 0x32ef6469
140001595            int64_t buffer2 = (zx.o(0)).q
14000159a            int64_t var_90_1 = 0
1400015a3            int64_t buffer2_1 = sub_1400025d0(8)
1400015a8            buffer2 = buffer2_1
1400015b9            *buffer2_1 = var_130_2.q

```

Upon tracing the vars, we find out that our target is basically just var_130_2 and var_12c_2.

Hence, now that we have the "target" and the decryption routine, we can derive the intended input.


Solve.py:

```
import struct

part1 = 0x30df6179
part2 = 0x32ef6469

key = struct.pack("<f", 4.0)
encrypted = struct.pack("<II", part1, part2)

print(key.hex())
print(encrypted.hex())

passwd = ""

for i in range(len(encrypted)):
	passwd += chr(encrypted[i] ^ key[i%4])

print(passwd)
```




Written using GNU NANO
Decompiled using Binary Ninja
