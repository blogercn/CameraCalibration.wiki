相机标定校正，核心算法由OPENCV提供，主要提供两个方法，
findCirclesGrid
和
findChessboardCorners
两种方法实现标定，两种方法独立兼容
前一种方法比较快捷，后一种方法比较耗时
最后使用Imgproc.undistort实现图像校正

