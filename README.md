# STM32 Blink Application

Bu proje, STM32F103C8T6 mikrodenetleyicisi (Blue Pill) üzerinde C dili ve HAL kütüphanesi kullanılarak geliştirilmiş temel bir donanım otomasyon uygulamasıdır. 

##  Proje İçeriği

*   **GPIO Yönetimi:** Mikrodenetleyicinin pin durumları (lojik 0/1) doğrudan HAL fonksiyonları ile yönetildi.
*   **Donanım Geliştirme Araçları:** Kodun iskeleti STM32CubeMX ile oluşturuldu ve Visual Studio Code ortamında geliştirildi.
*   **Flash Bellek Yönetimi:** Geliştirilen firmware (bin dosyası), STM32_Programmer_CLI kullanılarak STLink üzerinden cihaza yazdırıldı.

##  Kullanılan Teknolojiler
*   **Programlama Dili:** C
*   **Donanım:** STM32F103C8T6
*   **Geliştirme Ortamı & Araçlar:** STM32CubeMX, VS Code, STLink, STM32 Programmer CLI
