# Word Count on Big Data

## Purpose
> To run a word count program on Big Data (Gutenberg Project Files: https://www.gutenberg.org/) using Hadoop and Spark to compare the performance between the two frameworks

## Step 0-0) Data Acquisition and Preparation
> Every Machine should have at least 100GB HD

    wget -w 2 -m http://www.gutenberg-tar.com/gutenberg_txt.7z
    sudo apt-get install p7zip-full
    7za x gutenberg_txt.7z
    tar -xvf gutenberg_txt.tar

![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image001.png?raw=true)

> Gutenberg repository (total uncompressed size of all files is about 35GB) consists of several text files (books), each one with some Mbytes. This kind of scenario is not ideal when using HDFS; it would be better to have a small number of larger files. Because of that, the files on each extracted directory were concatenated together using the following command:

    find 1/ -type f -exec cat {} \; > 1_cat.txt
    find 2/ -type f -exec cat {} \; > 2_cat.txt
    find 3/ -type f -exec cat {} \; > 3_cat.txt
    …

![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image002.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image003.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image004.png?raw=true)

> Additionally, the smaller files (<100MB) were concatenated together to improve performance.

![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image005.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image006.png?raw=true)

## Step 0-1) Cluster creation

![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image007.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image008.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image009.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image010.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image011.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image012.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image013.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image014.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image015.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image016.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image017.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image018.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image019.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image020.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image021.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image022.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image023.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image024.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image025.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image026.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image027.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image028.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image029.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image030.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image031.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image032.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image033.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image034.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image035.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image036.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image037.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image038.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image039.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image040.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image041.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image042.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image043.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image044.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image045.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image046.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image047.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image048.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image049.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image050.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image051.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image052.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image053.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image054.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image055.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image056.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image057.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image058.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image059.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image060.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image061.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image062.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image063.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image064.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image065.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image066.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image067.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image068.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image069.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image070.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image071.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image072.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image073.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image074.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image075.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image076.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image077.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image078.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image079.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image080.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image081.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image082.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image083.png?raw=true)
![](https://github.com/rembertmagri/bigdata-frameworks/blob/master/images/image084.png?raw=true)
