This is a summary of the steps required to run a .cpp file with dependence on libtorch. If you want to run on cpu, you can perform these steps in your home directory. For access to a gpu you can go to interactive node.

Additionally to use the hpcviewer GUI, one must pass the -X argument when they ssh.

````md
module load conda
conda activate
module swap gcc/12.2.0 gcc/11.2.0
````

Now that the environment is set up, we need to make our build/directory structure. The following is just one such example and should be modified to meet the need of the user.

````md
mkdir example-app
cd example-app
````
Make a example-app.cpp file of the following form

````md
#include <torch/torch.h>
#include <iostream>

// If running on cpu, can change torch::kCUDA to "cpu"
torch::Device device(torch::kCUDA);

int main() {
          torch::Tensor tensor = torch::rand({2,3}).to(device);
            std::cout << tensor << std::endl;
}
````

Make a CMakeLists.txt file of the following form

````md
cmake_minimum_required(VERSION 3.5 FATAL_ERROR)
project(example-app)

find_package(Torch REQUIRED)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${TORCH_CXX_FLAGS}")

add_executable(example-app example-app.cpp)
target_link_libraries(example-app "${TORCH_LIBRARIES}")
set_property(TARGET example-app PROPERTY CXX_STANDARD 17)
````

Then create and move to a build directory

````md
mkdir build
cd build
````

Configure cmake file and make. Note the difference in apostrophe and grave accent in this line.

````md
cmake -DCMAKE_PREFIX_PATH=`python3 -c 'import torch;print(torch.utils.cmake_prefix_path)'` ..
make
````

Can now run executable
````md
./example-app
````

To apply hpctoolkit to the code
````md
module load hpctoolkit
hpcrun -t ./example-app
hpcstruct OUTPUT_FOLDER_OF_HPCRUN
hpcprof OUTPUT_FOLDER_OF_HPCRUN
````

This process gives you an additional folder labeled as a database. One can use the hpcviewer GUI to see analyze the software. This should be done from a login node instead of a compute node.
````md
hpcviewer OUTPUT_FOLDER_OF_HPCPROF
````