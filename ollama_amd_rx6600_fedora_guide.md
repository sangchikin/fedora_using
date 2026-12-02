# Hướng dẫn cài Ollama-for-AMD trên Fedora với RX 6600

**Mục tiêu:** cài Ollama tự build, sử dụng ROCm/HIP để chạy inference
trên AMD Radeon RX 6600 8 GB VRAM, không dùng Docker.

> Tài liệu này được tổng hợp từ quá trình cài đặt và build thực tế trên
> máy Fedora của bạn ngày 29/11/2026. Các phiên bản gói và repository có
> thể thay đổi theo thời gian. Khi cài lại, hãy kiểm tra phiên bản
> Fedora và khả năng tương thích của các gói trước khi cài. Không thể
> bảo đảm mọi bản Fedora tương lai dùng nguyên xi các lệnh này.

------------------------------------------------------------------------

## 1. Cấu hình máy đã xác nhận

  Thành phần                        Cấu hình
  --------------------------------- --------------------------------------------------
  Hệ điều hành                      Fedora 45 KDE
  Kernel tại thời điểm build        `7.3.6-300.fc45.x86_64`
  GPU                               AMD Radeon RX 6600 (Navi 23)
  VRAM                              8 GB
  GPU PCI ID                        `1002:73ff`
  GPU architecture ROCm nhận diện   `gfx1032`
  Architecture dùng để build/test   `gfx1030`
  CPU                               Intel Core i3-12100F
  RAM                               16 GB
  Swap                              8 GB
  Ollama source                     `https://github.com/likelovewant/ollama-for-amd`
  Backend                           ROCm 7.2 (`rocm_v7_2`)

### Điểm quan trọng về RX 6600

ROCm nhận diện card RX 6600 là `gfx1032`. Trong quá trình thử nghiệm,
HIP và rocBLAS hoạt động sau khi dùng:

``` bash
HSA_OVERRIDE_GFX_VERSION=10.3.0
```

Vì vậy, lệnh chạy Ollama đã xác nhận trên máy này cũng dùng override đó.
Chỉ đặt biến môi trường cho lệnh cần chạy; không nên thêm override toàn
hệ thống ngay từ đầu.

------------------------------------------------------------------------

## 2. Các phiên bản ROCm đã chạy được

Các gói đã được cài và xác nhận trên máy:

-   `rocm-hip` --- 7.2.2
-   `rocm-hip-devel` --- 7.2.2
-   `rocm-runtime` --- 7.2.1
-   `rocm-runtime-devel` --- 7.2.1
-   `rocblas` --- 7.2.0
-   `rocblas-devel` --- 7.2.0
-   `rocminfo` --- 7.2.0
-   `hipblas-devel` --- cài bổ sung để CMake tìm được hipBLAS
-   Các thành phần LLVM/Clang/hipcc đi kèm ROCm

Các công cụ build:

-   Git 2.56.1
-   Go 1.27.4
-   CMake 4.3.0
-   Ninja 1.13.2
-   ROCm Clang 22.0.0

Đây là các phiên bản ghi nhận từ máy thực tế, không phải yêu cầu cứng
cho mọi Fedora release.

------------------------------------------------------------------------

## 3. Cài công cụ và thư viện phát triển

### 3.1. Cập nhật hệ thống

``` bash
sudo dnf upgrade --refresh
sudo reboot
```

Sau khi khởi động lại, xác nhận Fedora/kernel:

``` bash
cat /etc/fedora-release
uname -r
```

### 3.2. Cài công cụ build cơ bản

``` bash
sudo dnf install git golang cmake ninja-build gcc gcc-c++ make
```

### 3.3. Cài ROCm/HIP và thư viện cần thiết

Trên Fedora 45, các gói đã dùng trong quá trình build gồm:

``` bash
sudo dnf install \
  rocm-hip \
  rocm-hip-devel \
  rocm-runtime \
  rocm-runtime-devel \
  rocminfo \
  rocblas \
  rocblas-devel \
  hipblas-devel
```

Nếu một gói không tồn tại trong repository đang bật, **không tự thêm
repository lạ hoặc ép cài RPM không rõ nguồn gốc**. Kiểm tra gói bằng:

``` bash
dnf search rocm
dnf search hipblas
dnf provides '*/hip_runtime.h'
dnf provides '*/rocblas.h'
dnf provides '*/hipblas-config.cmake'
```

Trong lần build đầu tiên, CMake báo thiếu
`hipblasConfig.cmake`/`hipblas-config.cmake`. Gói xử lý đúng là:

``` bash
sudo dnf install hipblas-devel
```

Kiểm tra file CMake sau cài:

``` bash
ls -l /usr/lib64/cmake/hipblas/
```

Phải thấy file cấu hình hipBLAS, thường là `hipblas-config.cmake`.

> Không dùng lại Copr `@rocm-packagers-sig/rocm` trong hướng dẫn cũ: lần
> thử trước trên máy này trả về 404. Ưu tiên các gói Fedora chính thức
> tương thích với phiên bản Fedora đang cài.

### 3.4. Kiểm tra quyền GPU

``` bash
id
ls -l /dev/kfd
ls -l /dev/dri/renderD128
```

Tài khoản cần có quyền truy cập thiết bị GPU. Trên máy đã xác nhận, tài
khoản thuộc nhóm `video` và `render`.

Nếu thiếu nhóm:

``` bash
sudo usermod -aG video,render "$USER"
```

Sau đó đăng xuất và đăng nhập lại (hoặc reboot) để nhóm mới có hiệu lực.

### 3.5. Kiểm tra các công cụ

``` bash
git --version
go version
cmake --version
ninja --version
hipcc --version
hipconfig --full
```

Nếu `hipcc` không tìm thấy, kiểm tra:

``` bash
command -v hipcc
ls -l /usr/bin/hipcc
```

Trên máy đã build thành công, HIP compiler là Clang nằm trong:

``` text
/usr/lib64/rocm/llvm/bin/clang++
```

------------------------------------------------------------------------

## 4. Xác nhận ROCm nhìn thấy RX 6600

Chạy:

``` bash
rocminfo
```

Tìm thông tin GPU agent. Trên máy này, ROCm mặc định báo `gfx1032`.

Kiểm tra thêm với override:

``` bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 rocminfo
```

Trong output cần thấy GPU agent tương ứng `gfx1030`.

**Không kết luận Ollama chạy được chỉ từ `rocminfo`.** Tiếp tục kiểm tra
HIP kernel và rocBLAS ở các bước sau.

------------------------------------------------------------------------

## 5. Kiểm tra HIP kernel trước khi build Ollama

Bước này giúp xác định HIP compiler và GPU runtime hoạt động độc lập với
Ollama.

### 5.1. Tạo file test

``` bash
cat > ~/hip_test.cpp <<'EOF'
#include <hip/hip_runtime.h>
#include <iostream>
#include <vector>

__global__ void add_one(int* data) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    data[i] += 1;
}

int main() {
    int count = 16;
    int* device_data = nullptr;
    std::vector<int> host_data(count, 0);

    int device_count = 0;
    hipError_t err = hipGetDeviceCount(&device_count);
    if (err != hipSuccess) {
        std::cerr << "hipGetDeviceCount failed: "
                  << hipGetErrorString(err) << "\n";
        return 1;
    }

    std::cout << "HIP devices: " << device_count << "\n";
    if (device_count < 1) return 1;

    hipMalloc(&device_data, count * sizeof(int));
    hipMemcpy(device_data, host_data.data(),
              count * sizeof(int), hipMemcpyHostToDevice);

    add_one<<<1, count>>>(device_data);
    hipDeviceSynchronize();

    hipMemcpy(host_data.data(), device_data,
              count * sizeof(int), hipMemcpyDeviceToHost);

    std::cout << "GPU computation result: "
              << host_data[0] << "\n";

    hipFree(device_data);
    return 0;
}
EOF
```

### 5.2. Compile và chạy

``` bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 \
hipcc --offload-arch=gfx1030 \
  ~/hip_test.cpp \
  -L/usr/lib64 -lamdhip64 \
  -o ~/hip_test
```

Chạy:

``` bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 ~/hip_test
```

Kết quả đã xác nhận thành công trên máy:

``` text
HIP devices: 1
GPU computation result: 1
```

Nếu bước này lỗi, chưa nên build Ollama. Hãy xử lý ROCm/HIP trước.

------------------------------------------------------------------------

## 6. Kiểm tra rocBLAS

Ollama ROCm backend cần các thư viện toán học GPU. Máy đã kiểm tra được
rocBLAS bằng một chương trình SGEMM nhỏ.

### 6.1. Xác nhận header và thư viện

``` bash
ls -l /usr/include/rocblas/rocblas.h
ls -l /usr/lib64/librocblas.so*
```

Nếu thiếu header, kiểm tra/cài gói `rocblas-devel`.

### 6.2. Tạo chương trình kiểm tra

``` bash
cat > ~/rocblas_test.cpp <<'EOF'
#include <iostream>
#include <rocblas/rocblas.h>

int main() {
    rocblas_handle handle;
    rocblas_status status = rocblas_create_handle(&handle);
    if (status != rocblas_status_success) {
        std::cerr << "rocblas_create_handle failed\n";
        return 1;
    }

    const int m = 2, n = 2, k = 2;
    const float alpha = 1.0f, beta = 0.0f;
    float A[] = {1, 3, 2, 4};
    float B[] = {5, 7, 6, 8};
    float C[] = {0, 0, 0, 0};

    float *dA, *dB, *dC;
    hipMalloc(&dA, sizeof(A));
    hipMalloc(&dB, sizeof(B));
    hipMalloc(&dC, sizeof(C));

    hipMemcpy(dA, A, sizeof(A), hipMemcpyHostToDevice);
    hipMemcpy(dB, B, sizeof(B), hipMemcpyHostToDevice);
    hipMemcpy(dC, C, sizeof(C), hipMemcpyHostToDevice);

    status = rocblas_sgemm(
        handle,
        rocblas_operation_none,
        rocblas_operation_none,
        m, n, k,
        &alpha,
        dA, m,
        dB, k,
        &beta,
        dC, m
    );

    hipDeviceSynchronize();
    hipMemcpy(C, dC, sizeof(C), hipMemcpyDeviceToHost);

    std::cout << "rocBLAS SGEMM result:\n";
    std::cout << C[0] << " " << C[2] << "\n";
    std::cout << C[1] << " " << C[3] << "\n";

    hipFree(dA);
    hipFree(dB);
    hipFree(dC);
    rocblas_destroy_handle(handle);

    return status == rocblas_status_success ? 0 : 1;
}
EOF
```

### 6.3. Compile và chạy

``` bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 \
hipcc --offload-arch=gfx1030 \
  ~/rocblas_test.cpp \
  -L/usr/lib64 -lrocblas -lamdhip64 \
  -o ~/rocblas_test
```

``` bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 ~/rocblas_test
```

Output đã thấy trên máy:

``` text
rocBLAS SGEMM result:
19 22
43 50
```

------------------------------------------------------------------------

## 7. Tải source Ollama-for-AMD

Repository đã dùng:

``` text
https://github.com/likelovewant/ollama-for-amd
```

Lần build thành công trong cuộc trao đổi này dùng commit:

``` text
2625ce0
```

Để tái tạo đúng source đó, clone đầy đủ rồi checkout commit:

``` bash
cd ~
git clone https://github.com/likelovewant/ollama-for-amd.git
cd ~/ollama-for-amd
git checkout 2625ce0
```

Xác nhận:

``` bash
git rev-parse --short HEAD
```

Kết quả cần là `2625ce0`.

> Nếu commit không còn có sẵn hoặc repository đã thay đổi cấu trúc, kiểm
> tra lịch sử upstream trước khi dùng một commit mới. Không trộn các
> hướng dẫn build từ những phiên bản repository khác nhau.

------------------------------------------------------------------------

## 8. Cấu hình CMake cho RX 6600

Máy đã cấu hình thành công với backend ROCm 7.2 và architecture
`gfx1030`:

``` bash
cd ~/ollama-for-amd

cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DOLLAMA_LLAMA_BACKENDS=rocm_v7_2 \
  -DAMDGPU_TARGETS=gfx1030 \
  -DOLLAMA_BUILD_PARALLEL=2
```

Ý nghĩa các tùy chọn:

-   `Release`: build tối ưu hiệu năng.
-   `OLLAMA_LLAMA_BACKENDS=rocm_v7_2`: chọn backend ROCm 7.2.
-   `AMDGPU_TARGETS=gfx1030`: build cho architecture override đã xác
    nhận hoạt động trên RX 6600.
-   `OLLAMA_BUILD_PARALLEL=2`: giới hạn mức build song song, phù hợp hơn
    với RAM 16 GB.

Nếu CMake báo configure thành công và tạo `build`, tiếp tục.

------------------------------------------------------------------------

## 9. Build Ollama và backend ROCm

Chạy:

``` bash
cd ~/ollama-for-amd
cmake --build build --parallel 2
```

Build có thể tải llama.cpp và mất thời gian. Không đóng terminal giữa
chừng.

Kết quả quan trọng đã xuất hiện khi build thành công:

``` text
[15/15] Completed 'ollama-llama-server-rocm_v7_2'
```

Kiểm tra binary:

``` bash
ls -lh ./ollama
./ollama --help
```

Trên máy đã build, binary có dung lượng khoảng 35 MB và `--help` hiển
thị các lệnh như `serve`, `run`, `pull`, `list`.

### 9.1. Kiểm tra backend ROCm được cài vào build

``` bash
ls -lah ~/ollama-for-amd/build/lib/ollama/rocm_v7_2/
```

Các file/thư viện quan trọng đã thấy:

-   `libggml-hip.so`
-   `libamdhip64.so.7`
-   `libhipblas.so.3`
-   `librocblas.so.5`
-   `libhsa-runtime64.so.1`
-   `rocblas/`

Backend trong lần build này có dung lượng khoảng 1.4 GB. Các file thư
viện ROCm lớn là bình thường.

------------------------------------------------------------------------

## 10. Khởi chạy Ollama bằng ROCm

### 10.1. Mở server

Mở terminal thứ nhất:

``` bash
cd ~/ollama-for-amd

HSA_OVERRIDE_GFX_VERSION=10.3.0 \
OLLAMA_LLM_LIBRARY=rocm_v7_2 \
./ollama serve
```

Giữ terminal này mở. Không nhấn `Ctrl+C` trong lúc sử dụng.

Server mặc định lắng nghe tại:

``` text
http://127.0.0.1:11434
```

### 10.2. Xác nhận RX 6600 được nhận diện

Trong log cần có dòng tương tự:

``` text
inference compute ... library=ROCm compute=gfx1030
name="AMD Radeon RX 6600"
total="8.0 GiB"
available="7.9 GiB"
```

Đây là log đã xác nhận trên máy thực tế.

Điều này chứng minh: - Ollama đã nạp backend ROCm. - Ollama nhận diện RX
6600. - Ollama đọc được VRAM 8 GB.

Tuy nhiên, để xác nhận inference thật sự chạy trên GPU, phải tải model
và chạy thử.

### 10.3. Vì sao cần giữ terminal server mở?

Các lệnh `pull`, `run`, `list`, `ps` cần kết nối đến Ollama server.

Nếu đóng terminal đang chạy `./ollama serve`, lệnh pull sẽ báo:

``` text
Error: could not connect to ollama server,
run 'ollama serve' to start it
```

Không cần cài thêm Ollama từ Fedora chỉ để sửa lỗi này. Dùng đúng binary
tự build:

``` bash
~/ollama-for-amd/ollama
```

------------------------------------------------------------------------

## 11. Tải và chạy model coding

### 11.1. Model nên thử đầu tiên

Đề xuất:

``` bash
cd ~/ollama-for-amd
./ollama pull qwen2.5-coder:7b
```

Đây là model chuyên coding, khác với `qwen2.5:7b` là model Qwen2.5 tổng
quát.

Sau khi tải xong:

``` bash
./ollama run qwen2.5-coder:7b
```

Thử prompt:

``` text
Viết một ứng dụng Astro có trang chủ, layout responsive,
header, footer và một component hiển thị danh sách bài viết.
Giải thích cấu trúc file trước khi viết code.
```

Thoát phiên chat bằng `/bye`.

### 11.2. Model khác để so sánh

Có thể thử thêm:

``` bash
./ollama pull deepseek-coder:6.7b
```

Các model khác đáng đánh giá gồm Rnj-1 8B, OpenCoder 8B, Granite Code
8B, StarCoder2 7B và CodeGemma 7B. Trước khi tải, kiểm tra đúng tên/tag
trên Ollama Library; tag có thể thay đổi hoặc không có trong registry.

Không nên tải tất cả cùng lúc. Với RAM 16 GB và VRAM 8 GB, hãy tải và
đánh giá từng model.

### 11.3. Model 7B có phải file 8 GB không?

Không. `qwen2.5-coder:7b` là model khoảng 7 tỷ tham số; tag Ollama mặc
định dùng bản quantized, dung lượng tải thường thấp hơn 8 GB. Dung lượng
model trên ổ đĩa không đồng nghĩa VRAM cần thiết khi chạy.

RX 6600 có 8 GB VRAM. Context càng lớn càng tăng bộ nhớ cần dùng. Bắt
đầu với context 4K hoặc 8K trước, rồi mới thử cao hơn.

------------------------------------------------------------------------

## 12. Kiểm tra model có thực sự chạy trên GPU

Khi server đang chạy và model đã được tải, mở terminal thứ hai:

``` bash
cd ~/ollama-for-amd
./ollama run qwen2.5-coder:7b
```

Trong terminal thứ ba, kiểm tra trạng thái:

``` bash
cd ~/ollama-for-amd
./ollama ps
```

`ollama ps` có thể hiển thị mức phân bổ CPU/GPU, tùy phiên bản. Đồng
thời có thể kiểm tra GPU bằng:

``` bash
rocm-smi
```

Nếu lệnh `rocm-smi` không có, kiểm tra công cụ quản lý GPU có sẵn trong
bộ ROCm của Fedora. Không coi việc model được tải xuống là bằng chứng
model đã chạy trên GPU.

Quan sát log server khi model được nạp. Tìm các dòng liên quan đến: -
ROCm/HIP - GPU layers - RX 6600 - VRAM allocation - runner
initialization

Nếu model không nạp được, lưu toàn bộ log lỗi trước khi thay đổi cấu
hình.

------------------------------------------------------------------------

## 13. Cách sử dụng hằng ngày

### Mỗi lần muốn chạy Ollama

**Terminal 1 --- server:**

``` bash
cd ~/ollama-for-amd

HSA_OVERRIDE_GFX_VERSION=10.3.0 \
OLLAMA_LLM_LIBRARY=rocm_v7_2 \
./ollama serve
```

**Terminal 2 --- sử dụng model:**

``` bash
cd ~/ollama-for-amd
./ollama list
./ollama run qwen2.5-coder:7b
```

Một số lệnh thường dùng:

``` bash
./ollama list
./ollama ps
./ollama show qwen2.5-coder:7b
./ollama stop qwen2.5-coder:7b
```

### Tạo shortcut shell tùy chọn

Có thể thêm alias vào `~/.bashrc`:

``` bash
echo 'alias ollama-local="$HOME/ollama-for-amd/ollama"' >> ~/.bashrc
source ~/.bashrc
```

Sau đó dùng:

``` bash
ollama-local list
ollama-local run qwen2.5-coder:7b
```

Alias chỉ rút gọn đường dẫn. Server vẫn phải được khởi động với các biến
ROCm như hướng dẫn ở trên.

------------------------------------------------------------------------

## 14. Kết nối Roo Code / VS Code

Khi Ollama server đang chạy ở `127.0.0.1:11434`, một công cụ hỗ trợ
Ollama có thể kết nối tới endpoint local này.

Thông tin cơ bản:

-   Provider: Ollama
-   Base URL: `http://127.0.0.1:11434`
-   Model: `qwen2.5-coder:7b`

Tên trường cấu hình có thể khác theo phiên bản Roo Code. Kiểm tra hướng
dẫn của phiên bản Roo Code đang cài.

Lưu ý quan trọng: model local 7B có thể viết và sửa code nhỏ, nhưng có
thể yếu khi phải hiểu repository lớn, lập kế hoạch nhiều bước hoặc chỉnh
sửa nhiều file. Hãy thử với một dự án nhỏ trước khi giao quyền thao tác
trên dự án thật. Sao lưu hoặc dùng Git commit trước khi để coding agent
sửa nhiều file.

------------------------------------------------------------------------

## 15. Các lỗi đã gặp và cách xử lý

### Lỗi 1: CMake không tìm thấy hipBLAS

Thông báo:

``` text
Could not find package configuration file provided by "hipblas"
hipblasConfig.cmake
hipblas-config.cmake
```

Cách xử lý đã thành công:

``` bash
sudo dnf install hipblas-devel
```

Kiểm tra:

``` bash
ls -l /usr/lib64/cmake/hipblas/
```

Sau đó build tiếp:

``` bash
cd ~/ollama-for-amd
cmake --build build --parallel 2
```

Không cần xóa thư mục `build` nếu chỉ thiếu dependency và cấu hình còn
hợp lệ.

### Lỗi 2: `ollama pull` không kết nối server

Thông báo:

``` text
Error: could not connect to ollama server
```

Nguyên nhân thường gặp: terminal server đã đóng hoặc tiến trình `serve`
đã dừng.

Mở terminal mới và chạy lại:

``` bash
cd ~/ollama-for-amd

HSA_OVERRIDE_GFX_VERSION=10.3.0 \
OLLAMA_LLM_LIBRARY=rocm_v7_2 \
./ollama serve
```

Giữ terminal mở. Sau đó ở terminal khác chạy `./ollama pull ...`.

### Lỗi 3: `ollama: command not found`

Đây là bình thường nếu chưa cài binary vào PATH. Không cần cài gói
`ollama-base` của Fedora để dùng bản tự build.

Dùng:

``` bash
cd ~/ollama-for-amd
./ollama --help
```

Hoặc gọi bằng đường dẫn đầy đủ:

``` bash
~/ollama-for-amd/ollama --help
```

### Lỗi 4: `ollama --version` báo version `0.0.0`

Trong lần build này, `./ollama --version` hiển thị:

``` text
Warning: could not connect to a running Ollama instance
Warning: client version is 0.0.0
```

Nhưng `./ollama --help` hoạt động bình thường và binary chạy được. Vì
vậy không nên kết luận build hỏng chỉ dựa vào chuỗi version `0.0.0`.
Kiểm tra bằng `--help`, chạy server và kiểm tra GPU.

### Lỗi 5: GPU không được nhận diện

Kiểm tra theo thứ tự:

``` bash
id
ls -l /dev/kfd
ls -l /dev/dri/renderD128
rocminfo
HSA_OVERRIDE_GFX_VERSION=10.3.0 rocminfo
```

Sau đó thử chạy server:

``` bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 \
OLLAMA_LLM_LIBRARY=rocm_v7_2 \
./ollama serve
```

Nếu log vẫn không nhận GPU, không cài lại toàn bộ hệ thống ngay. Thu
thập log và xác định lỗi nằm ở quyền thiết bị, ROCm runtime, thư viện
backend hay architecture.

------------------------------------------------------------------------

## 16. Những điều không nên làm

1.  Không cài song song nhiều bản Ollama khác nhau rồi nhầm binary tự
    build với bản Fedora.
2.  Không đóng terminal `ollama serve` khi đang dùng `pull` hoặc `run`.
3.  Không xóa thư mục `build` chỉ vì một dependency còn thiếu.
4.  Không ép cài RPM từ repository không rõ nguồn gốc hoặc trộn các
    phiên bản ROCm không tương thích.
5.  Không đặt `HSA_OVERRIDE_GFX_VERSION` toàn hệ thống khi chưa có lý
    do.
6.  Không kỳ vọng model 14B--30B chạy tốt trên 8 GB VRAM và RAM 16 GB.
7.  Không đánh giá hiệu năng chỉ từ việc Ollama nhận diện được GPU; phải
    chạy inference thực tế.
8.  Không để coding agent tự sửa dự án quan trọng mà không có Git commit
    hoặc bản sao lưu.

------------------------------------------------------------------------

## 17. Checklist cài lại nhanh

Dùng checklist này sau khi cài Fedora mới:

-   [ ] Cập nhật Fedora và reboot.
-   [ ] Cài Git, Go, CMake, Ninja, GCC/G++.
-   [ ] Cài ROCm HIP, runtime, rocBLAS và hipBLAS development.
-   [ ] Kiểm tra nhóm `video`, `render` và thiết bị `/dev/kfd`.
-   [ ] `rocminfo` nhìn thấy GPU.
-   [ ] HIP test trả về `HIP devices: 1` và kết quả `1`.
-   [ ] rocBLAS test trả về ma trận `19 22 / 43 50`.
-   [ ] Clone repository và checkout commit cần dùng.
-   [ ] CMake configure với `rocm_v7_2` và `gfx1030`.
-   [ ] Build hoàn tất backend `ollama-llama-server-rocm_v7_2`.
-   [ ] `./ollama --help` chạy được.
-   [ ] Khởi chạy server bằng `HSA_OVERRIDE_GFX_VERSION=10.3.0`.
-   [ ] Log nhận diện `AMD Radeon RX 6600`, `gfx1030`, VRAM 8 GiB.
-   [ ] Pull model coder.
-   [ ] Chạy inference và kiểm tra phân bổ GPU.

------------------------------------------------------------------------

## 18. Tóm tắt cấu hình đã build thành công

Cấu hình CMake:

``` bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DOLLAMA_LLAMA_BACKENDS=rocm_v7_2 \
  -DAMDGPU_TARGETS=gfx1030 \
  -DOLLAMA_BUILD_PARALLEL=2
```

Lệnh build:

``` bash
cmake --build build --parallel 2
```

Lệnh chạy server:

``` bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 \
OLLAMA_LLM_LIBRARY=rocm_v7_2 \
./ollama serve
```

Lệnh tải model coder:

``` bash
./ollama pull qwen2.5-coder:7b
```

Lệnh chạy model:

``` bash
./ollama run qwen2.5-coder:7b
```

**Trạng thái đã xác nhận ngày 29/11/2026:** HIP kernel test thành công;
rocBLAS SGEMM test thành công; Ollama binary build được; ROCm backend
`rocm_v7_2` build được; Ollama server nhận diện AMD Radeon RX 6600 với
`gfx1030` và 8 GiB VRAM. Việc chạy inference model coder cần được kiểm
tra riêng sau khi tải model.

**Đưa vào ZED json setting**
// Zed settings
//
// For information on how to configure Zed, see the Zed
// documentation: https://zed.dev/docs/configuring-zed
//
// To see all of Zed's default settings without changing your
// custom settings, run `zed: open default settings` from the
// command palette (cmd-shift-p / ctrl-shift-p)
{
  "agent": {
    "default_profile": "minimal",
    "default_model": {
      "provider": "ollama",
      "model": "qwen2.5-coder:7b"
    },
    "favorite_models": [],
    "model_parameters": []
  },
  "agent_servers": {
    "cursor": {
      "type": "registry"
    },
    "github-copilot-cli": {
      "type": "registry"
    }
  },
  "base_keymap": "VSCode",
  "ui_font_size": 16,
  "buffer_font_size": 15,
  "theme": {
    "mode": "dark",
    "light": "One Light",
    "dark": "Ayu Mirage"
  },
  "language_models": {
    "ollama": {
      "api_url": "http://localhost:11434",
      "auto_discover": false,
      "available_models": [
        {
          "name": "qwen2.5-coder:7b",
          "display_name": "Qwen 2.5 Coder 7B (code)",
          "max_tokens": 16384,
          "supports_tools": true
        },
        {
          "name": "qwen3:8b",
          "display_name": "Qwen 3 8B (thinking)",
          "max_tokens": 16384,
          "supports_tools": true,
          "supports_thinking": true
        }
      ]
    }
  }
}


# Hướng dẫn cài đặt và build Ollama-for-AMD trong Toolbox (Fedora 45)

**Mục tiêu:** Cài đặt môi trường ROCm/HIP và tự biên dịch `ollama-for-amd` bên trong container `toolbox` trên Fedora 45 KDE Plasma để chạy inference trên **AMD Radeon RX 6600 (8 GB VRAM)**, giữ cho hệ thống gốc (`/usr`) hoàn toàn sạch sẽ và không cần dùng Docker.

---

## 1. Cấu hình phần cứng và môi trường tham chiếu

| Thành phần | Thông số |
| :--- | :--- |
| **Hệ điều hành Host** | Fedora 45 KDE Plasma (Wayland) |
| **Môi trường Build/Run** | Fedora Toolbox (`ollama-rocm`) |
| **GPU** | AMD Radeon RX 6600 (Navi 23, 8 GB VRAM) |
| **Kiến trúc GPU nhận diện / Build** | `gfx1032` $\rightarrow$ Override sang `gfx1030` (`HSA_OVERRIDE_GFX_VERSION=10.3.0`) |
| **CPU / RAM** | Intel Core i3-12100F / 16 GB RAM (Swap 8 GB) |
| **Source Code** | `https://github.com/likelovewant/ollama-for-amd` (Commit: `2625ce0`) |
| **Backend ROCm** | ROCm 7.2 (`rocm_v7_2`) |

> **Lưu ý kiến trúc:** `toolbox` chia sẻ trực tiếp thư mục `/home`, mạng `localhost` và tự động gắn các thiết bị phần cứng (`/dev/kfd`, `/dev/dri`) từ máy host. Nhờ đó, toàn bộ gói phát triển nặng nằm gọn trong container, còn mã nguồn, file thực thi và thư mục model (`~/.ollama`) nằm trên `/home` của bạn.

---

## 2. Quy trình cài đặt và build từng bước

### Bước 1: Kiểm tra quyền GPU trên máy Host (Chỉ làm 1 lần)

Mở terminal (`Konsole`) trên máy host Fedora 45 (chưa vào `toolbox`) để kiểm tra quyền truy cập thiết bị GPU:

```bash
id
ls -l /dev/kfd /dev/dri/renderD128
```

* **Yêu cầu:** Tài khoản người dùng phải thuộc hai nhóm `video` và `render`, đồng thời hai thiết bị `/dev/kfd` và `/dev/dri/renderD128` phải tồn tại.
* Nếu thiếu nhóm `video` hoặc `render`, chạy lệnh sau trên host rồi đăng xuất và đăng nhập lại (hoặc khởi động lại máy):

```bash
sudo usermod -aG video,render "$USER"
```

---

### Bước 2: Tạo và truy cập container Toolbox riêng

Tạo một container `toolbox` tách biệt dành riêng cho môi trường ROCm/Ollama để không xung đột với các môi trường lập trình khác:

```bash
toolbox create ollama-rocm
toolbox enter ollama-rocm
```

* **Xác nhận:** Dấu nhắc lệnh chuyển sang dạng `⬢ [user@toolbox ~]$`. Từ bước này trở đi, mọi lệnh đều thực hiện **bên trong** `toolbox`.

---

### Bước 3: Cài đặt công cụ build và bộ thư viện ROCm 7.2

Cập nhật các gói trong container và cài đặt đầy đủ công cụ biên dịch cùng thư viện ROCm/HIP/rocBLAS/hipBLAS:

```bash
sudo dnf upgrade --refresh -y
sudo dnf install -y \
  git golang cmake ninja-build gcc gcc-c++ make \
  rocm-hip rocm-hip-devel \
  rocm-runtime rocm-runtime-devel \
  rocminfo rocblas rocblas-devel hipblas-devel
```

* **Xác nhận sau khi cài:**

```bash
ls -l /usr/lib64/cmake/hipblas/
hipcc --version
```

Phải thấy file `hipblas-config.cmake` trong thư mục CMake của `hipblas` và lệnh `hipcc` hiển thị phiên bản trình biên dịch thành công.

---

### Bước 4: Xác nhận Toolbox nhận diện RX 6600 với override `gfx1030`

Kiểm tra `rocminfo` với biến môi trường `HSA_OVERRIDE_GFX_VERSION=10.3.0`:

```bash
HSA_OVERRIDE_GFX_VERSION=10.3.0 rocminfo | grep -E "Name:|Marketing Name:"
```

* **Xác nhận:** Kết quả hiển thị agent `gfx1030` và tên card `AMD Radeon RX 6600`.

---

### Bước 5: Chạy kiểm tra HIP Kernel và rocBLAS trước khi build

Kiểm tra khả năng biên dịch và thực thi tính toán thực tế trên GPU trước khi build Ollama.

#### 5.1. Kiểm tra HIP Kernel

```bash
cat > ~/hip_test.cpp <<'EOF'
#include <hip/hip_runtime.h>
#include <iostream>
#include <vector>

__global__ void add_one(int* data) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    data[i] += 1;
}

int main() {
    int count = 16;
    int* device_data = nullptr;
    std::vector<int> host_data(count, 0);

    int device_count = 0;
    hipError_t err = hipGetDeviceCount(&device_count);
    if (err != hipSuccess || device_count < 1) {
        std::cerr << "HIP device error\n";
        return 1;
    }

    std::cout << "HIP devices: " << device_count << "\n";
    hipMalloc(&device_data, count * sizeof(int));
    hipMemcpy(device_data, host_data.data(), count * sizeof(int), hipMemcpyHostToDevice);

    add_one<<<1, count>>>(device_data);
    hipDeviceSynchronize();

    hipMemcpy(host_data.data(), device_data, count * sizeof(int), hipMemcpyDeviceToHost);
    std::cout << "GPU computation result: " << host_data[0] << "\n";

    hipFree(device_data);
    return 0;
}
EOF

HSA_OVERRIDE_GFX_VERSION=10.3.0 \
hipcc --offload-arch=gfx1030 ~/hip_test.cpp -L/usr/lib64 -lamdhip64 -o ~/hip_test

HSA_OVERRIDE_GFX_VERSION=10.3.0 ~/hip_test
```

* **Kết quả mong đợi:**
  ```text
  HIP devices: 1
  GPU computation result: 1
  ```

#### 5.2. Kiểm tra rocBLAS (SGEMM)

```bash
cat > ~/rocblas_test.cpp <<'EOF'
#include <iostream>
#include <rocblas/rocblas.h>

int main() {
    rocblas_handle handle;
    if (rocblas_create_handle(&handle) != rocblas_status_success) return 1;

    const int m = 2, n = 2, k = 2;
    const float alpha = 1.0f, beta = 0.0f;
    float A[] = {1, 3, 2, 4};
    float B[] = {5, 7, 6, 8};
    float C[] = {0, 0, 0, 0};

    float *dA, *dB, *dC;
    hipMalloc(&dA, sizeof(A));
    hipMalloc(&dB, sizeof(B));
    hipMalloc(&dC, sizeof(C));

    hipMemcpy(dA, A, sizeof(A), hipMemcpyHostToDevice);
    hipMemcpy(dB, B, sizeof(B), hipMemcpyHostToDevice);
    hipMemcpy(dC, C, sizeof(C), hipMemcpyHostToDevice);

    rocblas_status status = rocblas_sgemm(
        handle, rocblas_operation_none, rocblas_operation_none,
        m, n, k, &alpha, dA, m, dB, k, &beta, dC, m
    );

    hipDeviceSynchronize();
    hipMemcpy(C, dC, sizeof(C), hipMemcpyDeviceToHost);

    std::cout << "rocBLAS SGEMM result:\n";
    std::cout << C[0] << " " << C[2] << "\n";
    std::cout << C[1] << " " << C[3] << "\n";

    hipFree(dA); hipFree(dB); hipFree(dC);
    rocblas_destroy_handle(handle);
    return status == rocblas_status_success ? 0 : 1;
}
EOF

HSA_OVERRIDE_GFX_VERSION=10.3.0 \
hipcc --offload-arch=gfx1030 ~/rocblas_test.cpp -L/usr/lib64 -lrocblas -lamdhip64 -o ~/rocblas_test

HSA_OVERRIDE_GFX_VERSION=10.3.0 ~/rocblas_test
```

* **Kết quả mong đợi:**
  ```text
  rocBLAS SGEMM result:
  19 22
  43 50
  ```
* *(Tùy chọn)* Xóa các file test tạm sau khi xác nhận thành công:
  ```bash
  rm -f ~/hip_test* ~/rocblas_test*
  ```

---

### Bước 6: Tải mã nguồn và biên dịch Ollama-for-AMD

Clone repository và checkout đúng commit đã kiểm chứng (`2625ce0`):

```bash
cd ~
git clone https://github.com/likelovewant/ollama-for-amd.git
cd ~/ollama-for-amd
git checkout 2625ce0
```

Cấu hình CMake với backend `rocm_v7_2`, mục tiêu `gfx1030` và giới hạn 2 luồng build song song để phù hợp với 16 GB RAM:

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DOLLAMA_LLAMA_BACKENDS=rocm_v7_2 \
  -DAMDGPU_TARGETS=gfx1030 \
  -DOLLAMA_BUILD_PARALLEL=2
```

Tiến hành biên dịch (quá trình này mất khoảng 15–25 phút, không đóng terminal giữa chừng):

```bash
cmake --build build --parallel 2
```

* **Xác nhận build thành công:**
  * Dòng cuối hiển thị: `[15/15] Completed 'ollama-llama-server-rocm_v7_2'`.
  * Kiểm tra thư viện backend và binary:
    ```bash
    ls -lah ~/ollama-for-amd/build/lib/ollama/rocm_v7_2/
    ./ollama --help
    ```

---

## 3. Vận hành hằng ngày và kết nối Zed Editor

### 3.1. Khởi chạy Ollama Server (Trong Toolbox)

Mở **Tab Terminal 1**, truy cập container và khởi động server:

```bash
toolbox enter ollama-rocm
cd ~/ollama-for-amd

HSA_OVERRIDE_GFX_VERSION=10.3.0 \
OLLAMA_LLM_LIBRARY=rocm_v7_2 \
./ollama serve
```

* Giữ tab terminal này mở trong suốt quá trình sử dụng.
* Kiểm tra log khởi động có hiện `library=ROCm compute=gfx1030`, `name="AMD Radeon RX 6600"` và `total="8.0 GiB"`.

### 3.2. Tải và kiểm tra model (Tab Terminal 2)

Mở **Tab Terminal 2** (vào `toolbox enter ollama-rocm`):

```bash
cd ~/ollama-for-amd
./ollama pull qwen2.5-coder:7b
./ollama pull qwen3:8b
./ollama run qwen2.5-coder:7b
```

Kiểm tra mức sử dụng GPU khi model đang nạp:

```bash
./ollama ps
rocm-smi
```

### 3.3. Cấu hình kết nối với Zed Editor trên Host

Vì `toolbox` dùng chung mạng localhost với máy host, **Zed Editor** cài trên Fedora host có thể kết nối trực tiếp tới `http://localhost:11434`. Thêm cấu hình sau vào file `settings.json` của Zed:

```json
{
  "agent": {
    "default_profile": "minimal",
    "default_model": {
      "provider": "ollama",
      "model": "qwen2.5-coder:7b"
    }
  },
  "language_models": {
    "ollama": {
      "api_url": "http://localhost:11434",
      "auto_discover": false,
      "available_models": [
        {
          "name": "qwen2.5-coder:7b",
          "display_name": "Qwen 2.5 Coder 7B (code)",
          "max_tokens": 16384,
          "supports_tools": true
        },
        {
          "name": "qwen3:8b",
          "display_name": "Qwen 3 8B (thinking)",
          "max_tokens": 16384,
          "supports_tools": true,
          "supports_thinking": true
        }
      ]
    }
  }
}
```
