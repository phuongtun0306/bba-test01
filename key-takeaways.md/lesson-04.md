#1. Object
##1.1 Object là gì? Tại sao cần Object
"Object (đối tượng) là kiểu dữ liệu cần dùng để lưu trữ 1 tập hợp các cặp key - value (khóa - giá trị)

VD:
let sinhVien = {
  hoTen: "Phuong Nguyen",
  tuoi: 18;
  lop: "12A1"
};"
Mục đích: gom trọn trong 1 biến duy nhất, dễ quản lý, dễ truyền đi

#1.2 Cách khai báo object
Cách 1: (phổ biến)

let xe = {
hang: "Toyota",
mau: "Trắng",
namSanXuat: 2023
};

Cách 2: 

let xe = new Object();
xe.hang = "Toyota";
xe.mau = "Trắng";
xe.namSanXuat = 2023;
Quy tắc đặt tên key:

- "key" có chứa dấu cách: cần đặt key trong dấu nháy kép " "
- key không chứa dấu cách (string không có dấu cách, không có ký tự đặc biệt): không cần đặt trong dấu nháy kép"

##1.3 Truy xuất dữ liệu trong object
Cách 1: Dùng dấu chấm (phổ biến)

let sinhVien  = { hoTen: "Lan", tuoi: 22};

console.log(sinhVien.hoTen); // "Lan"
console.log(sinhVien.tuoi); // 22

Cách 2: Dùng dấu ngoặc vuông [  ]

console.log(sinhVien["hoTen"]; // "Lan"
Lưu ý: KHi nào bắt buộc dùng dấu ngoặc vuông để truy xuất dữ liệu

a) Trường hợp key có chứa dấu cách hoặc ký tự đặc biệt

VD: 

let sinhVien = {
"full name": "Lan",
"so tuoi": 22
};

console.log(sinhVien["full name"]); // "Lan"

2. Trường hợp key là biến

let keyName = "hoTen";
console.log(sinhVien[keyName]); // "Lan" ✅
console.log(sinhVien.hoTen); ❌

##1.4 Gán giá trị cho Object
VD: 

let sinhVien = {hoTen: "Lan", tuoi: 22};

// Sửa giá trị đã được khai báo
sinhVien.tuoi = 23;
console.log(sinhVien.tuoi); // 23

// Thêm key mới chưa được khai báo trước đó ->> tự tạo key mới
sinhVien.email = "lannt@gmailcom";
console.log(sinhVien.email); // "lannt@gmailcom"

console.log(sinhVien);
->> Kết quả hiển thị là: 
{ hoTen: "Lan", tuoi: 22, email: "lannt@gmail.com" }

// Xóa thuộc tính

let sinhVien =  {hoTen: "Lan", tuoi: 22};
delete sinhVien.tuoi;

console.log(sinhVien);  // {hoTen:"Lan" }

Lưu ý: Delete chỉ xóa thuộc tính khỏi Object, không xóa biến

##1.5 Object lồng nhau
Giá trị (value) của key có thể là bất kỳ kiểu dữ liệu nào, kể cả 1 object khác

VD: 

let sinhVien = {
hoTen: "Minh",
tuoi: 21,
diaChi: {
     soNha: "12",
     duong: "Lê Lợi",
     thanhPho: "Hồ Chí Minh"
}
};

#II. Array (Mảng)
##2.1 Khái niệm
Array là gì?

Mảng là kiểu dữ liệu được dùng để lưu trữ một danh sách có thứ tự các giá trị

VD: 

let monHoc = ["Toán", "Văn","Anh"];

let traiCay = ["Cam", "Táo" , "Xoài"];

Mảng có thể chứa nhiều kiểu dữ liệu khác nhau

##2.2 Truy xuất dữ liệu trong mảng
Cú pháp: Lấy phần tử theo index (chỉ số)

let monHoc = ["Toán", "Văn", "Anh" ];

console.log(monHoc[0]); // Toán -- lấy phần tử STT = 1

console.log(monHoc[1]); // "Văn" -- lấy phần tử STT = 2
...

##2.3 Thao tác với phần tử trong mảng
// Lấy phần tử cuối cùng

monHoc[monHoc.length];

// Lấy phần tử gần cuối cùng

monHoc[monHoc.length-1];

// Đếm số phần tử

console.log(monHoc.length);

// Gán lại giá trị cho phần tử theo index

monHoc[1] = "Vật lý";

console.log(monHoc[1]); // "Vật lý"

// Thêm phần tử vào cuối

let monHoc = ["Toán", "Văn"];

monHoc.push("Hóa);

console.log(monHoc); // ["Toán", "Văn", "Hóa"];

// Xóa phần tử ở cuối

let monBiXoa = monHoc.pop();

console.log(monBiXoa);  // "Hóa"
console.log(monHoc); // ["Toán", "Văn"]

// Xóa phần tử ở đầu

monHoc.shift();

console.log(monHoc); // ["Văn"]

// Thêm phần tử ở đầu

monHoc.unshift("Anh");
console.log(monHoc); // ["Anh", "Văn"]

#III. Function
##3.1 Khái niệm

Hàm là một khối lệnh được đặt tên, có thể gọi lại nhiều lần mà không cần viết lại code

->> VIết 1 lần dùng lại nhiều lần

##3.2 Cú pháp khai báo function (chưa chạy hàm)

function tenHam () {
 // các dòng lệnh bên trong
}

Trong đó:

- function: từ khóa bắt buộc
- tenHam: tên hàm do bạn đặt
- { } đoạn code sẽ thực thi

VD: 

function xinChao() {
console.log("Hello World!");
}

Lưu ý: Quy tắc đặt tên hàm

- Tên hàm phải bắt đầu bằng động từ, mô tả hành động mà hàm thực hiện (VD: tinhTong, layDuLieu, kiemTra....)

##3.3 Cú pháp gọi hàm (để chạy hàm)

tenHam();

VD: 

function xinChao() {
console.log("Hello World");
}

xinChao(); // "Hello World"

##3.4 Function với tham số

VD:
*/ Phần khai báo

function gioiThieu(ten, tuoi, gioiTinh) {
 console.log(" Tôi là: " + ten + " - Tuổi: " + tuoi + " - Giới tính: " + gioiTinh);
}

*/ Phần gọi hàm

gioiThieu(Phương, 18, Nữ);
gioiThieu(Trung, 23, Nam);

Lưu ý: Thứ tự quan trọng: Argument truyền vào theo đúng thứ tự parameter khai báo

Trường hợp nếu truyền thiếu Argument: kết quả trả về vị trí của tham số truyền thiếu đó là undefined

VD:

function chao(ten) {
console.log("Xin chào " + ten + "!");
}
chao(); // "Xin chào undefined!"

##3.5 Function có giá trị trả về: return

Ngoài việc làm gì đó (in ra console), hàm còn có thể trả về kết quả để dùng tiếp
- Không có return: chỉ làm
- Có return: làm xong trả kết quả

IV. Phạm vi của biến
Phạm vi xác định nơi mà biến có thể truy cập javaScript có ba loại phạm vi: 
- Block scope (khối)
- Function scope (hàm)
- Toàn cục (Global)

##4.1 */ Phạm vi khối (Block)

- biến được khai báo trong cặp ngoặc nhọn 
var: không bị giới hạn bởi cặp ngoặc nhọn (đặt trong hay ngoài ngoặc nhọn đều có ý nghĩa)
let/const: bị giới hạn bởi cặp ngoặc nhọn, ra ngoài bị "undefined"

VD: 

if (true) {
var varVariable = "var không có block scope";
let letVariable = "let có block scope";
const constVariable = "const cũng có block scope";
}

console.log(varVariable); // OK - var không bị giới hạn bởi block
console.log(letVariable); // Error: letVariable is not defined
console.log(constVariable); // Error: constVariable is not defined

##4.2 */ Phạm vi hàm (Function)

- Biến được khai báo trong một hàm 
- Cả let/var/const ra ngoài hàm đều bị undefined 

VD: 

function myFunction() {
var functionScoped = "Chỉ có thể truy cập trong hàm này";
let alsoFunctionScoped = "Tương tự";

console.log(functionScoped); // OK
}

console.log(functionScoped); // Error: functionScoped is not defined

##4.3 */ Toàn cục (Global)

- Biến được khai báo ở một dòng code tự do, không nằm trong khối hay hàm 

VD: 

var globalVar = "Tôi là biến toàn cục";
let globalLet = "Tôi cũng là biến toàn cục";

function testFunction() {
console.log(globalVar); // Truy cập được
console.log(globalLet); // Truy cập được
}

#V. Break và Continue
##5.1 Break
- Dùng để thoát hoàn toàn khỏi vòng lặp ngay lập tức

VD1: 

// Thoát khi tìm thấy giá trị
for (let i = 0; i < 10; i++) {
if (i === 5) {
break; // Thoát vòng lặp khi i = 5
}
console.log(i);
}
// Output: 0, 1, 2, 3, 4

VD2: 

// Ví dụ thực tế: Tìm phần tử đầu tiên
const numbers = [1, 3, 8, 7, 9, 11];
let firstEven = null;

for (let num of numbers) {
if (num % 2 === 0) {
firstEven = num;
break; // Dừng ngay khi tìm thấy
}
}

##5.2 Continue

- Dùng để bỏ qua phần còn lại của vòng lặp hiện tại và chuyển sang lần lặp tiếp theo

VD1: 

// Bỏ qua số chẵn
for (let i = 0; i < 10; i++) {
if (i % 2 === 0) {
continue; // Bỏ qua số chẵn
}
console.log(i);
}
// Output: 1, 3, 5, 7, 9

VD2: 

// Ví dụ thực tế: Lọc dữ liệu
const scores = [85, 92, 78, 95, 60, 88];
console.log("Điểm >= 80:");
for (let i = 0; i < scores.length; i++) {
const score = scores[i];
if (score < 80) {
continue; // Bỏ qua điểm < 80
}
console.log(score);
}
// Output: 85, 92, 95, 88

#VI. Câu điều kiện nâng cao

##6.1 Câu điều kiện if ... else...if

- Kiểm tra nhiều điều kiện theo thứ tự

Lưu ý: Không giới hạn số lần else...if

VD: 

let score = 85;

if (score >= 90) {
console.log("Xuất sắc");
} else if (score >= 80) {
console.log("Giỏi");
} else if (score >= 70) {
console.log("Khá");
} else if (score >= 60) {
console.log("Trung bình");
} else {
console.log("Yếu");
}

##6.2 Ternary operator (toán tử điều kiện)

- Cách viết ngắn gọn cho if...else đơn giản

VD: 

let age = 20;

let status = (age>=18) ? "Người lớn" : "Trẻ em";
console.log(status); // Người lớn

Có thể lồng nhau (nên cẩn thận với mức độ phức tạp)

let score = 75;
let grade = score >= 90 ? "A" :
score >= 80 ? "B" :
score >= 70 ? "C" :
score >= 60 ? "D" : "F";

#VII. Vòng lặp nâng cao
##7.1 for...in loop

- Dùng để duyệt qua các thuộc tính (properties) của một object.

VD:

// Với Array (không khuyến khích)
const colors = ["red", "green", "blue"];
for (let index in colors) {
console.log(index + ": " + colors[index]);
}
// Output:
// 0: red
// 1: green
// 2: blue

##7.2 forEach Method

- Method của Array để thực thi một function cho mỗi phần tử. Không thể dùng break hoặc continue

VD: 

const numbers = [1, 2, 3, 4, 5];
numbers.forEach(function(value) {
console.log(value);
});