## Dependencies

`$ sudo dpkg --add-architecture i386 && sudo apt update -y`<br>
`$ sudo apt install build-essential g++-multilib libc6-dev-i386`

# Instalation

### Linux

- cd iw1x-server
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