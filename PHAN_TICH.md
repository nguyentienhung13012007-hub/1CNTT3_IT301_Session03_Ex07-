# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
|---|---|---|
| 1 |1 |10600000 |10000000
| 2 |2|11200000|10600000
| 3 |3 |11800000 |11200000

Vì sao năm 1 vẫn đúng:
vì năm đầu tiên số dư vẫn là 10000000 nên cho ra kết quả 
## 2. Phần ghép đúng
prev = balance_after(principal, rate, years - 1)
interest = prev * rate // 100
return prev + interest
## 3. years = 0 và cơ sở đúng
sai ở if years==1 và gọi tiếp balance_after()gây RecursionError
sửa: if years == 0:
    return principal
## 4. Chạy tay history(10000000, 6, 2)
Tầng years = 1 trả về None
vì   thực hiện append sẽ sửa list tại chỗ 
tầng years==2 sẽ trả về AttributeError 
## 5. history sau khi sửa; số lời gọi
def history(principal, rate, years):
    if years == 0:
        return [principal]
    prev_list = history(principal, rate, years - 1)
    prev_balance = prev_list[-1]
    cur_balance = prev_balance + (prev_balance * rate // 100)
    return prev_list + [cur_balance]
## 6. Làm tròn từng năm và làm tròn ở cuối
vì:
Phần lẻ bị cắt sớm không được cộng dồn lãi kép
(1000,2,3)
| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---|---|---|---|---|
|1000 |2 |3 |1060 | 1061|
