# CANN Samples on Ascend 910B Simulator

> Documentation is current as of 22.10.2026.

## 1. Install CANN

Open the [CANN download page][cann-download] and select:

1. `9.2.0`;
2. `A2` or `950PR/DT` platform — both packages include the `dav-2201` simulator files;
3. `X86_64` CPU architecture;
4. `veLinux`;
5. `Offline installation (Runfile)`.

Download and install CANN:

```bash
wget https://ascend-cann-open.obs.cn-north-4.myhuaweicloud.com/CANN/CANN%209.2.0/Ascend-cann_9.2.0_linux-x86_64.run
sudo bash ./Ascend-cann_9.2.0_linux-x86_64.run --full
```

The installer may ask you to accept the software license agreement. Enter `y` to continue.

Load the CANN environment:

```bash
source /usr/local/Ascend/cann-9.2.0/set_env.sh
```

Check the compiler:

```bash
command -v bisheng
bisheng --version
```

## 2. Download CANN Samples

```bash
git clone https://gitcode.com/cann/cann-samples.git
cd cann-samples

python3 -m venv .venv
source .venv/bin/activate
pip install numpy

mkdir -p build-sim/logs
export CAMODEL_LOG_PATH="$PWD/build-sim/logs"
```

Submodules are not required for Hello World, VAdd and MatMul used in this guide. The remaining commands must be run from the `cann-samples` directory.

## 3. Hello World

Build:

```bash
cmake -G Ninja \
  -S Samples/0_Introduction/01_simd_cpp_api/00_quickstart/hello_world \
  -B build-sim/hello \
  -DCMAKE_ASC_ARCHITECTURES=dav-2201 \
  -DCMAKE_ASC_RUN_MODE=sim \
  -DCMAKE_BUILD_TYPE=Release

ninja -C build-sim/hello
```

Run:

```bash
./build-sim/hello/demo
```

Expected output:

```text
[AIV Block 0/8] [Block (0/8)]: Hello World!!!
...
[AIV Block 7/8] [Block (7/8)]: Hello World!!!
```

## 4. VAdd

The vector-add example is named `add` in the repository.

Build:

```bash
cmake -G Ninja \
  -S Samples/0_Introduction/01_simd_cpp_api/01_add/add \
  -B build-sim/vadd \
  -DCMAKE_ASC_ARCHITECTURES=dav-2201 \
  -DCMAKE_ASC_RUN_MODE=sim \
  -DCMAKE_BUILD_TYPE=Release

ninja -C build-sim/vadd
```

Run:

```bash
./build-sim/vadd/demo
```

Expected output:

```text
test pass!
```

## 5. MatMul

For `dav-2201`, use `matmul_basic_api`.

Build:

```bash
cmake -G Ninja \
  -S Samples/0_Introduction/01_simd_cpp_api/02_matrix/matmul_basic_api \
  -B build-sim/matmul \
  -DCMAKE_ASC_ARCHITECTURES=dav-2201 \
  -DCMAKE_ASC_RUN_MODE=sim \
  -DCMAKE_BUILD_TYPE=Release

ninja -C build-sim/matmul
```

Generate data, run and verify:

```bash
cd build-sim/matmul

python3 ../../Samples/0_Introduction/01_simd_cpp_api/02_matrix/matmul_basic_api/scripts/gen_data.py

./demo

python3 ../../Samples/0_Introduction/01_simd_cpp_api/02_matrix/matmul_basic_api/scripts/verify_result.py output/output.bin output/golden.bin

cd ../..
```

Expected output:

```text
error ratio: 0.0000, tolerance: 0.0001
test pass!
```

## 6. Run Again

In every new shell, load CANN first:

```bash
cd cann-samples
source /usr/local/Ascend/cann-9.2.0/set_env.sh
source .venv/bin/activate
```

Then run the required executable. Rebuilding is not necessary.

## Notes

- Ascend 910B uses the CANN architecture name `dav-2201`, not `dav-220`.
- Do not use `Samples/0_Introduction/matmul` for Ascend 910B; that example supports only `dav-3510`.

## Materials

- [Ascend C API][ascend-c-api]
- [CANN download page][cann-download]

<!-- Links -->
[ascend-c-api]: https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/latest/API/ascendcopapi/docs/zh/api/api_list.md
[cann-download]: https://www.hiascend.com/zh/cann/download
