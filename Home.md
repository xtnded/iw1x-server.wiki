# Instalation

## Linux

- cd iw1x-server1.
- mkdir build
- cd build
- cmake ..
- make

### Debug
cmake .. -DDEBUG_BUILD=ON

### Risky features
cmake .. -DENABLE_UNSAFE=ON

### SSL
cmake .. -DCOMPILE_SSL=ON

### cURL
cmake .. -DCOMPILE_CURL=ON 

### SQLITE
cmake .. -DCOMPILE_SQLITE=ON
