# Microfilm-Optoelectronics-20th_SmartCar
## 20届智能汽车竞赛缩微光电组国特识别代码开源---草莽
## 该开源代码仅供学习参考，不得进行商用
## 交流学习请加:草莽也（B站同名，可获取联系方式与粉丝群）
### 相关说明：
#### 20届智能汽车竞赛赛题规则：https://blog.csdn.net/zhuoqingjoking97298/article/details/143673441?ops_request_misc=&request_id=&biz_id=102&utm_term=20%E5%B1%8A%E6%99%BA%E8%83%BD%E8%BD%A6&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-2-143673441.142^v102^pc_search_result_base1&spm=1018.2226.3001.4187
#### 作品运行视频可见b站主页：草莽也
go函数为图像总识别函数，所处理图像数组为uint8 imgGray[IMG_H][IMG_W]，调用前需要将获取图像复制至 imgGray[IMG_H][IMG_W]数组中。
go函数各个部分以及相关函数调用皆有相关注释，具体细节不详细注释，愿学习者自由主观能动性。
deel_img文件为所调用的所有视觉函数部分，大约4000多行。
最终路程规划中线（断路区除外）储存在数组mid_line[]中，Stop_line为获取到有效前瞻，由于各个人处理方式不同，请自行读取误差。
如遇其他问题可及时反馈补充，继续更新。
