tabela

encontrar:
[tabela de exemplo](#template) - [calcular tamanho da imagem](#imgresize) - [lista de modelos em tabela](#tabela)



<a name="template"></a>

tabela template (WiP para a tabela maior)
| Geração |  |
| --- | --- |
| Ano |  |
| Imagem |  |
| conector |  |
| modelos |  |
| tipo de adaptador |  |
| imgs do adaptador |  |
| link do adaptador |  |
| ssd compativel |  |

<a name="tabela"></a>

| Geração | Gen.1 6+12 Pins | Gen.2 7+17 Pins | Gen.3&4 12+16 Pins | Gen.5 22+34 Pins | Gen.5 OEM |
| -- | -- | -- | -- | -- | -- |
| Ano | 2010L/2011M | 2012/2012L/2013E | 2013-2017 | 2016/2017 | 2016/2017
| Imagem | <img width="318" height="75" alt="image" src="https://github.com/user-attachments/assets/16f8cf9b-a712-4dd1-9567-b6cd8bb3fb51" /> | <img width="300" height="70" alt="image" src="https://github.com/user-attachments/assets/77e7bcdd-6518-4e86-a6d6-bf3dff1c2d33" /> | <img width="351" height="70" alt="image" src="https://github.com/user-attachments/assets/f20e67af-396a-4098-8a83-3342f521db5c" /> | <img width="300" height="50" alt="image" src="https://github.com/user-attachments/assets/e624a9ae-a5b2-478e-9957-41ee430d513e" /> | <img width="177" height="177" alt="image" src="https://github.com/user-attachments/assets/eb55149f-5711-4cb8-9893-dc03fd7ab7fc" /> |
| Conector | SATA III 6 Gb/s | SATA III 6 Gb/s | AHCI, PCI x2&x4 | PCIe x4 | PCIe (talvez?) |
| Modelo | MacBook Air 2010L/2011M 11"&13" (A1369,A1370) | MacBook Air 2012 11" & 13" (A1465, A1466)MacBook Pro 2012L 13" & 15" (A1425, A1398)iMac 2012L 2013E 21" & 27" (A1418, A1419) | MacBook Air 2013-2017 11", 13"(A1465, A1466)MacBook Pro 2013L-2015E 13", 15"(A1502, A1398)iMac 21" & 27" 2014-2017(A1418, A1419) (Fusion)Please note: no connector on HDD version of iMac | MacBook Pro 2016-2017 2TBT | Macbook Pro 2016 (820-00875): 656-0041, 656-0041A, 656-0042, 656-0042A, 656-0043, 656-0043A, 656-0044, 656-0044A,656-0045, 656-0045A, 656-0046A, 656-0046B, 656-0066A, 656-0069A, 656-0070A / All drives from 2016 model are compatible with 2017 model. / Macbook Pro 2017-Only (820-00840):  656-0067A, 656-0074A, 656-0074B, 656-0074C, 656-0074D, 656-0074E, 656-0076B / MacBook Pro 2017 model SSDs that are compatible with 2016: 656-0072A |
| tipo de adaptador | adaptador 6+12 SATA 2010-2011 Macbook air | | | | |
| imgs do adaptador | <img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/680c2aff-3e83-4a50-96d8-d4c4288e210f" /> | | | | |
| link adaptador | Data Recovery kit (SATA/USB Adapter)M.2 NGFF Adapter | Data Recovery kit (SATA/USB Adapter)M.2 NGFF Adapter iMac & Macbook PromSATA Adapter A1425-OnlyM.2 NGFF Adapter Air-Only! | Data Recovery kit (USB Adapter)Cheaper Desktop PCIE CardM.2 NVME AdapterWARNING:for iMac please put capton tape on back side of m.2 connector | Known working adapter: NFHKM.2 NVME 2240 Adapter | |
| SSD Compativel | Any brand M.2 SATA 2232..2280 SSD B-Key | A1425 fits only m.2 2260 SSD or mSATA | m.2 NVME 22802013/2014 devices need Bios update for nvme support(simply install High Sierra on original drive) once.Samsung Firmware update might be necessaryFix kernel panic on wake issue:sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0Kernel panic on wake should be fixed with the firmware update ofBig Sur | Known working SSD: Sabrent Rocket 22402240 SSDs are difficult to obtain but some use 2280 which work very well but protrude from the adapter and are taped to the side | Piernov: Note that the SSD_BOOT_L/SSD_PWR_EN_L circuit is different between 820-00875 (2016) and 820-00840 (2017). Only the schematics for 820-00875 is available, in this one U8640/R8645 are populated while R8641/R8642 are not. On the 820-00840 it's the opposite. to make 2017 SSD work on 2016 board, simply remove stuffed components and add NOSTUFF + R8620 <img width="605" height="243" alt="image" src="https://github.com/user-attachments/assets/b001c19a-60b9-4ff0-827f-856fa209d1d4" /> |


***

[ferramenta para calcular tamanho das imagens](https://red-route.org/code/image-resizing-calculator)

***

## Fontes:

[logi wiki](https://logi.wiki/index.php/Apple_SSD_connectors_and_adapters_list)

<a name="imgresize"></a>
