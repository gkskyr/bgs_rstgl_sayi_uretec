# COLLATZ CIPHER - PSEUDOCODE

## ANA ALGORİTMA: ENCRYPT_DECRYPT

```
FUNCTION encrypt_decrypt(text):
    result_chars = []
    result_bits = []
    text_length = LENGTH(text)
    previous_hash = NULL
    base_entropy = SHA256(CONCAT(text_length, MASTER_KEY))
    
    FOR position = 0 TO LENGTH(text) - 1:
        char = text[position]
        ascii_code = ASCII_CODE(char)
        position_entropy = SHA256(CONCAT(position, HEX(base_entropy)))
        
        seed, previous_hash = CALCULATE_SEED_HYBRID(
            ascii_code, 
            position, 
            text_length, 
            previous_hash, 
            MASTER_KEY, 
            position_entropy
        )
        
        result_chars, result_bits = PROCESS_CHAR(char, seed, result_chars, result_bits)
    
    RETURN CONCAT(result_chars), result_bits
END FUNCTION
```

## SEED HESAPLAMA: CALCULATE_SEED_HYBRID

```
FUNCTION calculate_seed_hybrid(ascii_code, position, text_length, previous_hash, master_key, entropy):
    IF master_key == NULL:
        master_key = MASTER_KEY
    
    IF entropy == NULL:
        entropy = GET_ENTROPY()
    
    occurrence_count = position + 1
    fib_offset = GET_FIBONACCI_OFFSET(occurrence_count)
    context_offset = (position * 17) + (text_length * 31) + 
                     (position * text_length * 7) + 
                     (position * position * 3) + 
                     (text_length * text_length * 2)
    
    master_key_hash = SHA256(master_key)
    master_offset = TO_INTEGER(master_key_hash[0:4]) MOD 100000
    entropy_offset = TO_INTEGER(entropy[0:4]) MOD 100000
    
    IF previous_hash != NULL:
        hash_input = CONCAT(position, text_length, master_key, HEX(previous_hash))
        hash_result = SHA256(hash_input)
        hash_offset = TO_INTEGER(hash_result[0:2]) MOD 50000
    ELSE:
        hash_input = CONCAT(position, text_length, master_key, "initial")
        hash_result = SHA256(hash_input)
        hash_offset = TO_INTEGER(hash_result[0:2]) MOD 50000
    
    base_seed = fib_offset + context_offset + hash_offset + master_offset + entropy_offset
    seed_material = CONCAT(base_seed, position, text_length, master_key)
    stretched = KEY_STRETCHING(seed_material, 1000)
    seed = TO_INTEGER(stretched[0:4])
    
    IF seed < 1:
        seed = ABS(seed) + 1
    
    seed = seed + 10000
    
    new_hash_input = CONCAT(position + 1, text_length, master_key, HEX(hash_result))
    new_hash = SHA256(new_hash_input)
    
    RETURN seed, new_hash
END FUNCTION
```

## KARAKTER İŞLEME: PROCESS_CHAR

```
FUNCTION process_char(char, seed, result_chars, result_bits):
    original_sequence = GET_COLLATZ_SEQUENCE(seed)
    original_bits = CONVERT_TO_BITS(original_sequence)
    L = LENGTH(original_bits)
    
    balanced_bits = APPLY_VON_NEUMANN(original_bits)
    IF balanced_bits IS EMPTY:
        balanced_bits = original_bits
    
    akacu = CALCULATE_AKACU(L)
    akacu_bits = NUMBER_TO_BITS(akacu)
    
    final_key = []
    FOR i = 0 TO LENGTH(original_bits) - 1:
        akacu_bit = akacu_bits[i MOD LENGTH(akacu_bits)]
        final_key[i] = original_bits[i] XOR akacu_bit
    
    IF LENGTH(final_key) < 8:
        extended_key = REPEAT(final_key, CEIL(8 / LENGTH(final_key)))
        final_key = extended_key[0:8]
    
    char_bits = CONVERT_TO_BITS(ASCII_CODE(char), 8)
    encrypted_bits = []
    
    FOR j = 0 TO 7:
        key_bit = final_key[j MOD LENGTH(final_key)]
        encrypted_bits[j] = char_bits[j] XOR key_bit
    
    char_code = BINARY_TO_INTEGER(encrypted_bits)
    
    IF char_code > 255:
        char_code = char_code MOD 256
    IF char_code < 0:
        char_code = ABS(char_code) MOD 256
    
    APPEND CHR(char_code) TO result_chars
    APPEND encrypted_bits TO result_bits
    
    RETURN result_chars, result_bits
END FUNCTION
```

## COLLATZ DİZİSİ: GET_COLLATZ_SEQUENCE

```
FUNCTION get_collatz_sequence(n):
    sequence = []
    temp_n = n
    
    IF temp_n < 1:
        RETURN [1]
    
    WHILE temp_n > 1:
        IF IS_POWER_OF_TWO(temp_n):
            APPEND temp_n TO sequence
            BREAK
        
        APPEND temp_n TO sequence
        
        IF temp_n MOD 2 == 0:
            temp_n = temp_n / 2
        ELSE:
            temp_n = 3 * temp_n + 1
    
    IF temp_n == 1:
        APPEND 1 TO sequence
    
    RETURN sequence
END FUNCTION
```

## BİT DÖNÜŞÜMÜ: CONVERT_TO_BITS

```
FUNCTION convert_to_bits(sequence):
    bits = []
    FOR EACH num IN sequence:
        IF num MOD 2 != 0:
            APPEND 1 TO bits
        ELSE:
            APPEND 0 TO bits
    RETURN bits
END FUNCTION
```

## VON NEUMANN DENGELEME: APPLY_VON_NEUMANN

```
FUNCTION apply_von_neumann(bits):
    balanced = []
    FOR i = 0 TO LENGTH(bits) - 2 STEP 2:
        pair = [bits[i], bits[i+1]]
        IF pair == [0, 1]:
            APPEND 0 TO balanced
        ELSE IF pair == [1, 0]:
            APPEND 1 TO balanced
    RETURN balanced
END FUNCTION
```

## AKACU HESAPLAMA: CALCULATE_AKACU

```
FUNCTION calculate_akacu(L):
    l_sequence = GET_COLLATZ_SEQUENCE(L)
    l_bits = CONVERT_TO_BITS(l_sequence)
    
    FOR start_pos = 0 TO LENGTH(l_bits) - 1:
        current_bits = l_bits[start_pos:]
        
        IF current_bits IS EMPTY:
            RETURN 1
        
        bit_string = CONCAT(current_bits)
        decimal_value = BINARY_TO_INTEGER(bit_string)
        mod_result = decimal_value MOD L
        
        IF GCD(mod_result, L) == 1:
            RETURN mod_result
    
    IF l_bits IS NOT EMPTY:
        bit_string = CONCAT(l_bits)
        decimal_value = BINARY_TO_INTEGER(bit_string)
        RETURN decimal_value MOD L
    
    RETURN 1
END FUNCTION
```

## FİBONACCI OFFSET: GET_FIBONACCI_OFFSET

```
FUNCTION get_fibonacci_offset(call_count):
    IF call_count == 1:
        RETURN 0
    
    fib_index = call_count - 1
    fib_sequence = GENERATE_FIBONACCI_SEQUENCE(fib_index + 1)
    fib_value = fib_sequence[fib_index - 1]
    
    IF call_count MOD 2 == 0:
        RETURN fib_value
    ELSE:
        RETURN -fib_value
END FUNCTION
```

## KEY STRETCHING: KEY_STRETCHING

```
FUNCTION key_stretching(seed_material, iterations):
    result = seed_material
    FOR i = 1 TO iterations:
        result = SHA256(TO_STRING(result))
    RETURN result
END FUNCTION
```

## ENTROPY: GET_ENTROPY

```
FUNCTION get_entropy():
    system_entropy = OS_URANDOM(16)
    python_entropy = SECRETS_TOKEN_BYTES(16)
    time_entropy = TO_BYTES(OS_TIMES())
    process_entropy = TO_BYTES(OS_GETPID())
    combined = system_entropy + python_entropy + time_entropy + process_entropy
    RETURN SHA256(combined)
END FUNCTION
```

