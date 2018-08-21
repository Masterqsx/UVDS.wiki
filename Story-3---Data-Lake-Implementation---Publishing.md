## Story 3 - Data Lake Implementation - Publishing Incoming Video into Structured Model
### Description
This task is about publishing ingested video into
a unified data model which will tag each video for future search or classification.

### Instruction
##### Video Processing basic
![Video Processing Basic](img/VideoProcessingBasic.png)
###### 1. Color Space
RGB color space is pretty straightforward. There is another called YUV color space. This encoding takes human perception into account, defined as luma(Y) and two chrominance(UV). The transformation between RGB and YUV(YCbCr) could be:
```
Y = wr*R + wg*G + wb*B
Cb = wCb*(B - Y)
Cr = wCr*(R - Y)
```
###### 2. Video Compression Standard
We will use H.264 for this project since it is the most popular video streaming standard. The composition of H.264 compression is:
![H.264.png](docs/img/H.264.png)
A image can be divided into different `slices` and `NAL(Network Abstraction Layer)` is a unit that can contain payload or meta data.

`Reference Frames` can be used to compress block with the same frame. `Motion Vectors` can be used for `Block Matching` that can use the stored residual and vector to construct current block.

###### 3. Digital Multimedia Container Format
**1. MPEG-4 (MP4) Format**  
The file specification of MP4 looks like this:
![MP4Format](docs/img/MP4Format.jpg)
`MoovBox` block stores all meta data for decoding. So the larger the video is, the larger this block is. That is why streaming MP4 file is slow since player needs to download complete `MoovBox` at first.

**2. m3u8 Format**  
m3u8 (m3u format with UTF-8) file is the indexing file for HTTP Live Streaming. A simple m3u8 indexing file looks like this:

![m3u8Format](img/m3u8Format.jpg)

Some common keywords look like this:
```
#EXTM3U                     m3u header, at the first line
#EXT-X-MEDIA-SEQUENCE       The index of the first TS file
#EXT-X-TARGETDURATION       The longest time of TS files
#EXT-X-ALLOW-CACHE          Cache allowed
#EXT-X-ENDLIST              End of m3u file
#EXTINF                     Extra info about the TS files
```

**3. MPEG-Transport Stream(TS) Format**
The basic element of TS format is TS packet. One TS packet could be PAT packet, PMT packet, multiple Audio packets, multiple Video packets and other info packets.

The overview of TS stream decoding is:
1. Find PAT packet with PID 0x0
2. Use program_map_PID to find PID of PMT packets
3. PMT packet contain Video/Audio packets' PID their codec(determine decoder) and PCR packets' PID.
4. Video/Audio packets are organized by PES format and one frame is one PES packet. Since one TS packet is only 184 Bytes but one frame is definitely larger than that, one PES packet is distributed in multiple TS packets. 

##### Video Stream Protocol
**1. HLS**

### Reference
[RGB, YUV](https://blog.csdn.net/leixiaohua1020/article/details/50534150)

[Video Encoding](https://blog.csdn.net/leixiaohua1020/article/details/18893769)

[Digital Processing In All](http://www.samirchen.com/video-concept/)

[Virtual HLS with MP4, m3u8](https://www.cnblogs.com/haibindev/p/8427503.html)

[HLS VS DASH VS HDS VS RTMP](https://www.jianshu.com/p/8b803ba0e526)

[MTEG-2 TS](https://blog.csdn.net/NB_vol_1/article/details/57416971)