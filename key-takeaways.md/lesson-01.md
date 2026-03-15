#1. Git và github
##1.1	Một số cấu hình mặc định cho git
	config username
	config mail
	config branch default (nhánh mặc định)

VD: 
git config --global username "Phuong Nguyen"
git config --global user.email "nguyenphuongtb3696@gmail.com"
git config --global init.defaultBranch main

##1.2	Cấu hình Terminal mặc định cho VS Code (chỉ áp dụng với máy Windows)
Từ màn hình VS Code, chọn Ctrl Shift P -> Chọn Terminal: Select Default Profile
- Hệ thống hiển thị nhiều giá trị, chọn luôn GitBash
- Kết quả hiển thị Terminal xanh đỏ nhiều màu là oke "

##1.3	Mở foler dự án trên Playwight
Từ màn hình trên Playwright, chọn Open > Open Folder > Chọn folder dự án trên máy local
Hướng dẫn: Khởi tạo playwright trên dự án vừa chọn
Gõ lệnh: npm init playwright@latest
Note: Chọn tất cả các câu hỏi là Yes, ngoại trừ câu hỏi: Add a GitHub Action workflow? ->> Chọn No

##1.4 Run test

#1.5 Đẩy code lên GiHub
- chạy lần lượt các câu lệnh sau theo đúng thứ tự: 

git init
git add .
git commit -m"init project"
git remote add origin <link> -- link được lấy trên github online
git push origin main

##1.6 Mời người khác vào dự án trên GitHub
1. Mở dự án trên github
2. Nhấn Setting của dự án
3. Nhấn Collloborator
- Add colloborator: minhphong306