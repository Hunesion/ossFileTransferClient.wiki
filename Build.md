# **시작하기** #


```bash
git clone https://github.com/HuneOpenUp/ossFileTransferClient.git

cd ossFileTransferClient/src

mkdir ./build;
cd ./build;
cmake -DCMAKE_BUILD_TYPE=Debug ..

make -j 4

./bin/ftc
```

## **릴리즈 빌드** ##
```bash
rm -rf ./build;
mkdir ./build;
cd ./build;
cmake ..
```