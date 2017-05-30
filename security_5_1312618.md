Welcome to the lab02-1412360-1412553-1312618 wiki!


Giải pháp: sử dụng mã hóa bất đối xứng
Mã hóa dữ liệu thuộc tính lương trong bảng nhân viên sử dụng thuật toán mã hóa RSA
Thêm vào bảng NHANVIEN thuộc tính MATKHAU và PUBKEY (public key: khóa công khai. Gán
mặc định là mã số nhân viên của từng nhân viên)
Thuộc tính mật khẩu (MATKHAU) là khóa bí mật (primary key)
Mỗi nhân viên (người dùng) sẽ có một khóa bí mật này. Khóa này chỉ người dùng là nhân viên
nắm giữ
Mật khẩu là dữ liệu nhạy cảm, nên sẽ mã hóa nó trước khi đưa vào cơ sở dữ liệu, dữ liệu này không cần giải mã
Áp dụng SHA1 để mã hóa
Tên đăng nhập là mã nhân viên đó
Với phương pháp này, chỉ có nhân viên mới xem được lương của chính mình, vì khi lưu xuống cơ sở dữ liệu thì lương đã được mã hóa. 
Nhân viên dùng khóa bí mật của mình để xem