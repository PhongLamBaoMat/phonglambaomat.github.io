# Phòng Làm Bảo Mật

Website nhật ký sử dụng giao diện [chirpy-hugo](https://github.com/cpalau/chirpy-hugo) của framework [Hugo](https://gohugo.io/)

## Tạo bài viết
```sh
hugo new content content/posts/<tiêu-đề-bài-viết>
```

## Triển khai website
1. Áp dụng chỉnh sửa giao diện chirpy-hugo
```sh
cd themes/chirpy-hugo
git apply chirpy-0001-remove-tags.patch
```
2. Triển khai
```sh
# Đang ở tại thư mục phonglambaotmat.github.io/
hugo server -D -t chirpy-hugo
```
