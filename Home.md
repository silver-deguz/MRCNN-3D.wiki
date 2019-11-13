Welcome to the MRCNN-3D wiki!

# Setting CUDA path and adding environment variables. 
`CUDA_PATH=/usr/local/cuda/` <br/>
`export PATH=/usr/local/cuda-8.0/bin:$PATH` (not sure if needed) <br/>
`export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64:$LD_LIBRARY_PATH` (not sure if needed) </br>

# Building NMS & ROI Align CUDA functions.
arch is defaulted to sm_35, change depending on GPU architecture used

`cd cuda_functions/nms_xD/src/cuda/` <br/>
`echo "Compiling nms kernels by nvcc..."`  <br/>
`nvcc -c -o nms_kernel.cu.o nms_kernel.cu -x cu -Xcompiler -fPIC -arch=sm_35`  <br/>
`cd ../../`  <br/>
`python build.py` <br/>
`cd ../../`

`cd cuda_functions/roi_align_xD/roi_align/src/cuda/` <br/> 
`echo "Compiling roi align kernels by nvcc..."` <br/>
`nvcc -c -o crop_and_resize_kernel.cu.o crop_and_resize_kernel.cu -x cu -Xcompiler -fPIC -arch=sm_35` <br/>
`cd ../../` <br/>
`python build.py` <br/>
`cd ../../`