conda activate EFNet

修改了测试时保存图片的逻辑，Test_image_event_restoration_model.py和测试配置文件
1. 测试Gopro数据集
python -m basicsr.test -opt options/test/GoPro/EFNet.yml
Test: psnr: 35.4443 ssim: 0.9717

2. 测试REBlur数据集 (微调的权重)
python -m basicsr.test -opt options/test/REBlur/Finetune_EFNet.yml
Test: psnr: 37.7272	 # ssim: 0.9730