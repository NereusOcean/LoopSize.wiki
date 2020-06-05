## ВВЕДЕНИЕ

Приложение написано на языке С++ с использованием фреймворка Qt. Для работы с файлом bmp был создан класс Bmp, алгоритмы для обработки bmp- изображения были написаны на базе использования средств Qt.

## Цель и условие работы.

Программа должна реализовывать весь следующий функционал по обработке bmp-файла

## Общие сведения

* 24 бита на цвет

* без сжатия

* файл всегда соответствует формату BMP (но стоит помнить, что версий у формата несколько)

* обратите внимание на выравнивание; мусорные данные, если их необходимо дописать в файл для выравнивания, должны быть нулями.

* обратите внимание на порядок записи пикселей

* все поля стандартных BMP заголовков в выходном файле должны иметь те же значения что и во входном (разумеется кроме тех, которые должны быть изменены).

Программа должна реализовывать весь следующий функционал по обработке bmp
файла:
1.Рисование квадрата с диагоналями. Квадрат определяется:

* Координатами левого верхнего угла

* Размером стороны

* Толщиной линий

* Цветом линий

* Может быть залит или нет (диагонали располагаются “поверх” заливки)

* Цветом которым он залит, если пользователем выбран залитый

2.Фильтр rgb-компонент. Этот инструмент должен позволять для всего изображения либо установить в 0 либо установить в 255 значение заданной компоненты. Функционал определяется

* Какую компоненту требуется изменить

* В какой значение ее требуется изменить

3.Поворот изображения (части) на 90/180/270 градусов. Функционал определяется

* Координатами левого верхнего угла области

* Координатами правого нижнего угла области

* Углом поворота

4.Рисование окружности. Окружность определяется:
 
* либо координатами левого верхнего и правого нижнего угла квадрата, в который она вписана, либо координатами ее центра и радиусом

* толщиной линии окружности

* цветом линии окружности

* окружность может быть залитой или нет

* цветом которым залита сама окружность, если пользователем выбрана залитая окружность

# 1. Функция Main().

В функции main() создается экземпляр класса MainWindow. Далее запускается метод exec().

```
int main(int argc, char *argv[])
{
QApplication a(argc, argv); MainWindow w;
w.show(); return a.exec();
}
```


# 2.1 Конструктор класса MainWindow()


MainWindow::MainWindow(QWidget *parent);

В конструкторе класса MainWindow инициализируются указатели на экземпляры классов classBmp, infoPic. Также так же задаются начальные настройки нужных компонент.

```
MainWindow::MainWindow(QWidget *parent) :
    QMainWindow(parent),
    ui(new Ui::MainWindow)
{
    ui->setupUi(this);
    img = new classBmp();
    info = new infoPic();
    pushButtonDrawSquare = 1;
    pushButtonRgbComp = 1;
    pushButtonRotate = 1;
    ui->MenuSquare->hide();
    ui->RgbCompBox->hide();
    ui->RotateMenu->hide();
}
```

# 2.2Слот обработки загрузки изображения on_open_triggered()

void MainWindow::on_actionOpen_file_triggered()

В слоте вызывается функция QFileDialog::getOpenFileName(), которая отображает окно выбора пути для загрузки изображения. После этого

 
запускается функция loadImage() класса Image, которая возвращает номер ошибки. Если в ходе выполнения функции loadImage() возникают ошибки, то запускается функция QMessageBox::critical(), которая выводит окно с ошибкой. Если ошибку в ходе выполнения функций не обнаружилось, то происходит дальнейшая проверка на версию bmp файла, в случае успешной проверки - изображение изображение загружается на сцену. В конце работы функция заполняет структуру information класса Info сведениями об изображении.

```
void MainWindow::on_actionOpen_file_triggered()
{
    QString filePath = QFileDialog::getOpenFileName(nullptr, "Choise picture bmp", "/home", "*.bmp");
    img->fileSaved = filePath;

    switch(img->loadImage(filePath.toLocal8Bit().constData())){
        case -1:
        QMessageBox::critical(this, "Error version", "This version of bmp image is not supported.");
        img->H = 0;
        img->W = 0;
        return;
    case -2:
        QMessageBox::critical(this, "Error path", "Wrong path, can't find file.");
        img->H = 0;
        img->W = 0;
        return;
    case -3:
        QMessageBox::critical(this, "Error picture", "Blank picture.");
        img->H = 0;
        img->W = 0;
        return;
    case -4:
        QMessageBox::critical(this, "Error size", "File size must not exceed 10000x10000 pixels");
        img->H = 0;
        img->W = 0;
        return;
    default:
        info->info.name = QFileInfo(filePath).baseName();
        info->info.path = QFileInfo(filePath).path() + "/" + info->info.name +".bmp";
        break;
    }
    info->info.size = img->bfh.filesize;
    info->info.width = img->bih.width;
    info->info.height = img->bih.height;
    info->info.isReadable = QFileInfo(filePath).isReadable();
    info->info.isWriteable = QFileInfo(filePath).isWritable();
    image = filePath;
    w =  ui->windowOfPic->width();
    h =  ui->windowOfPic->height();
    ui->windowOfPic->setPixmap(image.scaled(w,h, Qt::KeepAspectRatio));

}
```

# 2.3Слот обработки сохранения изображения on_save_triggered()


void MainWindow::on_actionSave_file_triggered()


В слоте вызывается функция QFileDialog::getSaveFileName(), которая отображает окно выбора пути для сохранения изображения. После этого запускается функция saveImage() класса Image, которая возвращает номер ошибки. Если во время сохранения изображения происходит ошибка, то запускается функция QMessageBox::critical(), которая выводит окно с ошибкой.


```
void MainWindow::on_actionSave_file_triggered()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To save image, upload it.");
    return;
    }

    QString filePath = QFileDialog::getSaveFileName(nullptr, "Choise picture bmp", "/home", "*.bmp");

    switch(img->saveImage(filePath.toLocal8Bit().constData())){
        case -1:
        QMessageBox::critical(this, "Error", "Unable to save blank image");
        return;
    case -2:
        QMessageBox::critical(this, "Error path", "The save path was entered incorrectly, try again.");
        return;
    default:
        info->info.name = QFileInfo(filePath).baseName();
        info->info.path = QFileInfo(filePath).path() + "/" + info->info.name +".bmp";
        break;
    }

}

```


# 2.4Слот обработки нажатие на кнопку rgb-фильтра on_ApplyButtonRgb_clicke


void MainWindow::on_ApplyButtonRgb_clicked()


В слоте определяются введенные данные пользователем, проверяют их на корректность и вызывает функцию rgb_comp() класса classbmp.


```
void MainWindow::on_ApplyButtonRgb_clicked()
{
    QString check = ui->comboBox->currentText();
     QString cmp = ui->comp->text();

    if(!isInteger(cmp)){
        QMessageBox::critical(this, "Error", "You must enter an integer between 0 and 255.");
        return;
    }

    if(check == "") return;
        img->rgb_comp(check,cmp.toInt());
        image = img->tempPath;
        w =  ui->windowOfPic->width();
        h =  ui->windowOfPic->height();
        ui->windowOfPic->setPixmap(image.scaled(w,h, Qt::KeepAspectRatio));

}
```

# 2.5 Слот обработки нажатия на кнопку меню отрисовки квадрата on_drawingSquare_clicked()

void MainWindow::on_drawingSquare_clicked();

Проверяет на наличие изображения если его нет вызывается  QMessageBox::critical() и сообщает об ошибке. Далее идет простая обработка кнопок, что бы понять показывать скрытые слои или спрятать.


```
void MainWindow::on_drawingSquare_clicked()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To draw a square on the image, upload it.");
    return;
    }
    if(!pushButtonDrawSquare){
         ui->MenuSquare->hide();
         pushButtonDrawSquare = 1;
    }else{
        pushButtonDrawSquare = 0;
        ui->MenuSquare->show();
    }
}
```

# 2.6 Слот обработки нажатия на кнопку отрисовки квадрата on_Draw_clicked()


void MainWindow::on_Draw_clicked();

Проверяет корректность данных, смотрит чтобы не ушли за границы изображения если что-то из этого происходит вызывается  QMessageBox::critical() с соответствующей ошибкой. Далее вызывается функция DrawSquare() из classbmp. Новое изображение загружается на сцену.


```void MainWindow::on_Draw_clicked()
{
    if(img->sizeSide ==0||img->widthLine == 0){
        QMessageBox::critical(this, "Error", "You must enter an integer greater than zero in the line Len or line width.");
        return;
    }
    if(img->x < 0|| img->y < 0|| img->x >= img->W|| img->y >= img->H || img->y  >= img->H - img->sizeSide || img->x >= img->W - img->sizeSide||img->x < img->widthLine - 1 || img->y  <  img->widthLine - 1 || img->x  > img->W - img->widthLine + 1 || img->y  > img->H - img->widthLine + 1 - img->widthLine + 1) {
        QMessageBox::critical(this, "Draw eror", "Selected area goes beyond the pictures, try again.");
        return;

    }


    img->DrawSquare(img->x,img->y,img->sizeSide,img->widthLine,img->tempColorLine,img->fillSquare, img->tempColorFill);
    image = img->tempPath;
    w =  ui->windowOfPic->width();
    h =  ui->windowOfPic->height();
    ui->windowOfPic->setPixmap(image.scaled(w,h, Qt::KeepAspectRatio));
}
```
# 2.7 Слот обработки нажатия на кнопку поворота части изображения on_pushButton_clicked()

void MainWindow::on_pushButton_clicked();

Загружаем введенные пользователем данные, проверка на отсутствия изображения, на не правильно введенные данные, на данные которые выходят из размера изображения используется QMessageBox::critical(); и выводим соответствующую ошибку. Далее вызов функции rotate(), поворот, загрузка на сцену.

```
void MainWindow::on_pushButton_clicked()
{
    QString check = ui->SelectGrad->currentText();
     QString X = ui->RotateX->text();
     QString Y = ui->RotateY->text();
     QString Len = ui->RotateLen->text();
     if(isInteger(X)&&isInteger(Y)&&isInteger(Len)){
         if(X.toInt() == 0||Y.toInt() == 0||Len.toInt() == 0){
             QMessageBox::critical(this, "Error", "You must enter an integer greater than 0");
             return;
         }
         if(Len.toInt() ==0){
             QMessageBox::critical(this, "Error", "You must enter an integer greater than zero in the line Len.");
             return;
         }
         if(X.toInt() < 0|| Y.toInt() < 0|| X.toInt() >= img->W|| Y.toInt() >= img->H || Y.toInt()  >= img->H - Len.toInt() || X.toInt() >= img->W - Len.toInt()) {
             QMessageBox::critical(this, "Draw error", "Selected area goes beyond the pictures, try again.");
             return;

         }
         img->rotate(X.toInt(),Y.toInt(),Len.toInt(),check);
         image = img->tempPath;
         w =  ui->windowOfPic->width();
         h =  ui->windowOfPic->height();
         ui->windowOfPic->setPixmap(image.scaled(w,h, Qt::KeepAspectRatio));
     }else{
         QMessageBox::critical(this, "Error", "You must enter an integer.");
         return;
     }
}
```

# 2.8 Слот обработки нажатия на кнопку меню поворота части изображения on_rotateImageButton_clicked()


void MainWindow::on_rotateImageButton_clicked();


Проверяет на наличие изображения если его нет вызывается  QMessageBox::critical() и сообщает об ошибке. Далее идет простая обработка кнопок, что бы понять показывать скрытые слои или спрятать.


```
void MainWindow::on_rotateImageButton_clicked()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To rotate the image, upload image.");
    return;
    }


    if(!pushButtonRotate){
         ui->RotateMenu->hide();
         pushButtonRotate = 1;
    }else{
        pushButtonRotate = 0;
        ui->RotateMenu->show();
    }
}
```


# 2.9	Слот обработки вывода информации on_info_triggered()


void MainWindow::on_info_triggered()


Если на момент нажатия на кнопку изображение не было загружено, то выполняется функция QMessageBox::critical(), которая выводит пользователю сообщение об ошибке.После этого вызывается функция setInfo класса Info.

```
void MainWindow::on_info_file_triggered()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To view information about an image, upload it.");
    return;
    }


    info->setInfo();
    info->show();

}
```


***


# Функции класса classbmp
## 3.1 Функция загрузки изображения loadImage()

int classBmp::loadImage(const char *file);

Функция принимает указатель на строку, являющуюся путем к файлу, который нужно открыть. Функцией fopen() открывает файл для считывания, а функцией fread() осуществляется считывание структур BITMAPFILEHEADER и BITMAPINFO. Далее под массив rgb выделяется память функцией new RGB*[]. В помощью вложенного цикла for и функции fread() считывается каждый пиксель изображения и помещается в массив rgb. Возвращаемым значением является -1 или -2, в случае возникновения ошибки при считывании или 0, если ошибок не было.

```

int classBmp::loadImage(const char *file) {
    FILE *f = fopen(file, "rb");
    if (!f){
        return -2;
    }
    fread(&bfh, sizeof(BitmapFileHeader), 1, f);
    fread(&bih, sizeof(BitmapInfoHeader), 1, f);

    H = bih.height;
    W = bih.width;
    printf("%d\n",bfh.pixelArrOffset);
    if(bfh.pixelArrOffset >= 54 && bfh.pixelArrOffset < 66){

        if (W == 0 || H == 0) {

            return-3;
        }

        if (H > 10000 || W > 10000){
            return -4;
        }
        size_t padding = 0;
        if ((W * 3) % 4){
            padding = 4 - (W * 3) % 4;
        }
        arr = new Rgb *[H];
        for (int i = 0; i < H; i++) {
            arr[i] = new Rgb[W + 1];
        }
        fseek(f, long(bfh.pixelArrOffset), SEEK_SET);
        for (int i = 0; i < H; i++) {
            int j;
            for (j = 0; j < W; j++) {
                fread(&arr[i][j], sizeof(Rgb), 1, f);
            }
            if (padding)
                fread(&arr[i][j], padding, 1, f);
        }
        fclose(f);
        return 0;
    }else {
        H = 0;
        W = 0;
        printf("\nunknow format bmp\n");
        return -1;
    }

}

``` 

## 3.2	Функция сохранения изображения saveImage()

int classBmp::saveImage(const char *file);
Функция принимает указатель на строку, являющуюся путем к файлу для сохранения. Функцией fopen() открывает файл для записи, а функцией fwrite() осуществляется запись в файл структур BITMAPFILEHEADER и BITMAPINFO. В	помощью вложенного цикла for и функции fwrite() каждый пиксель изображения из массива rgb записывается в файл. Возвращаемым значением является -1, в случае возникновения ошибки при считывании или 0, если ошибок не было.

```

int classBmp::saveImage(const char *file) {


    FILE *f = fopen(file, "wb");

    fwrite(&bfh, sizeof(bfh), 1, f);
    fwrite(&bih, sizeof(bih), 1, f);
    if (W == 0 || H == 0) {

        return-2;
    }
    if (!f){

        return -1;
    }
    size_t padding = 0;
    if ((bih.width * 3) % 4){
        padding = 4 - (bih.width * 3) % 4;
    }
    fseek(f, long(bfh.pixelArrOffset), SEEK_SET);
    for (int i = 0; i < bih.height; i++) {
        int j;
        for (j = 0; j < bih.width; j++) {
            fwrite(&arr[i][j], sizeof(Rgb), 1, f);
        }
        if (padding)
            fwrite(&arr[i][j], padding, 1, f);
    }
    fclose(f);
    return 0;
}
```


## 3.3 Функция rgb-компонента rgb_comp()

int classBmp::rgb_comp(QString comp, int value);

Функция принимает значение компоненты, которую необходимо изменить, и саму компоненту. Затем устанавливает значение данной компоненты в 0 или 255 для всего изображения.

```

int classBmp::rgb_comp(QString comp, int value) {

            if (comp == "Red") {
                for (int i = 0; i < bih.height; i++)
                    for (int j = 0; j < bih.width; j++)
                        arr[i][j].r = value;
            } else if (comp == "Green") {
                for (int i = 0; i < bih.height; i++)
                    for (int j = 0; j < bih.width; j++)
                        arr[i][j].g = value;
            } else if (comp == "Blue") {
                for (int i = 0; i < bih.height; i++)
                    for (int j = 0; j < bih.width; j++)
                        arr[i][j].b = value;
            }
            saveImage("tempImage.bmp");
            tempPath = "tempImage.bmp";

        return 0;
    }
```

## 3.4 Функция отрисовки квадрата с диагоналями DrawSquare()

int classBmp::DrawSquare(uint32_t x1, uint32_t y1, uint32_t len, uint32_t widthLine1, uint32_t *arrColor, bool fill, uint32_t *fillColor);

Функция принимает координаты левого верхнего угла, толщину линий, цвет, флаг на заливку и цвет заливки. С помощью вложенных циклов for отрисовываются сначала горизонтальные линии, затем вертикальные и диагонали. После проверяется: установлен ли флаг на заливку, если да, то квадрат заливается цветом fillColor.
 
```

int classBmp::DrawSquare(uint32_t x1, uint32_t y1, uint32_t len, uint32_t widthLine1, uint32_t *arrColor, bool fill, uint32_t *fillColor) {

        collorLine[0] = arrColor[0];
        collorLine[1] = arrColor[1];
        collorLine[2] = arrColor[2];

        if (fill) {
                for (int j = H - y1 - 2; j >= H - y1 - len; --j) {
                    for (int i = x1 + 1; i < x1 + len; ++i) {
                        arr[j][i].b = fillColor[0];
                        arr[j][i].g = fillColor[1];
                        arr[j][i].r = fillColor[2];
                    }
                }
            }
            for (int i = x1 - widthLine + 1; i <= x1 + len + widthLine - 1; ++i) {
                for (int j = 0; j < widthLine; ++j) {
                    arr[H - y1 + j - 1][i].r = arrColor[2];
                    arr[H - y1 + j - 1][i].g = arrColor[1];
                    arr[H - y1 + j - 1][i].b = arrColor[0];

                    arr[H - y1 - len - j - 1][i].r = arrColor[2];
                    arr[H - y1 - len - j - 1][i].g =arrColor[1];
                    arr[H - y1 - len - j - 1][i].b = arrColor[0];
                }
            }

            for (int i = H - 1 - y1 + widthLine - 1; i >= H - 1 - y1 - len - widthLine + 1; --i) {
                for (int j = 0; j < widthLine; ++j) {
                    arr[i][x1 - j].r = arrColor[2];
                    arr[i][x1 - j].g = arrColor[1];
                    arr[i][x1 - j].b = arrColor[0];

                    arr[i][x1 + len + j].r = arrColor[2];
                    arr[i][x1 + len + j].g = arrColor[1];
                    arr[i][x1 + len + j].b = arrColor[0];
                }
            }
            for (int i = 0; i < len; i++) {
                for (int j = 0; j < widthLine; j++) {
                    arr[H - y1 - i - 1][x1 + len - i - j].r = arrColor[2];
                    arr[H - y1 - i - 1][x1 + len - i - j].g = arrColor[1];
                    arr[H - y1 - i - 1][x1 + len - i - j].b = arrColor[0];

                    arr[H - y1 - i - 1][x1 + len - i + j].r = arrColor[2];
                    arr[H - y1 - i - 1][x1 + len - i + j].g = arrColor[1];
                    arr[H - y1 - i - 1][x1 + len - i + j].b = arrColor[0];

                    arr[H - y1 - len + i - 1][x1 + len - i - j].r = arrColor[2];
                    arr[H - y1 - len + i - 1][x1 + len - i - j].g = arrColor[1];
                    arr[H - y1 - len + i - 1][x1 + len - i - j].b = arrColor[0];

                    arr[H - y1 - len + i - 1][x1 + len - i + j].r = arrColor[2];
                    arr[H - y1 - len + i - 1][x1 + len - i + j].g = arrColor[1];
                    arr[H - y1 - len + i - 1][x1 + len - i + j].b = arrColor[0];
                }
            }

            saveImage("tempImage.bmp");
            tempPath = "tempImage.bmp";
        return 0;
    }
```


## 3.5	Функция поворота части изображения rotate()

int classBmp::rotate(int x1, int y1, int len, QString rotate);

Функция принимает координаты прямоугольной области и флаги rotate90 и rotate180, которые определяют на какой угол поворачивать части в области.

```

int classBmp::rotate(int x1, int y1, int len, QString rotate){
        if (W == 0 || H == 0) {

            return-2;
        }
        if (x1 < 0|| y1 < 0|| x1 >= W|| y1 >= H || y1  >= H - len || x1 >= W - len){

            return -1;
        }
        if (rotate == "90"){
            for (int m=0; m<3; m++)
                for (int i = 0; i<len; i++)
                    for (int j = i; j<len-i; j++){
                        Rgb tmp = arr[H-y1-i][x1 + j];
                        arr[H-y1-i][x1 + j] = arr[H-y1-j][x1 + len - i];
                        arr[H-y1-j][x1 + len - i] = arr[H-y1-len+i][x1 + len - j];
                        arr[H-y1-len+i][x1 + len - j] = arr[H-y1-len+j][x1 + i];
                        arr[H-y1-len+j][x1 + i] = tmp;
                    }
        }
        else if (rotate == "180"){
            for (int m=0; m<2; m++)
                for (int i = 0; i<len; i++)
                    for (int j = i; j<len-i; j++){
                        Rgb tmp = arr[H-y1-i][x1 + j];
                        arr[H-y1-i][x1 + j] = arr[H-y1-j][x1 + len - i];
                        arr[H-y1-j][x1 + len - i] = arr[H-y1-len+i][x1 + len - j];
                        arr[H-y1-len+i][x1 + len - j] = arr[H-y1-len+j][x1 + i];
                        arr[H-y1-len+j][x1 + i] = tmp;
                    }
        }
        else if(rotate == "270"){
            for (int i = 0; i<len; i++)
                for (int j = i; j<len-i; j++){
                    Rgb tmp = arr[H-y1-i][x1 + j];
                    arr[H-y1-i][x1 + j] = arr[H-y1-j][x1 + len - i];
                    arr[H-y1-j][x1 + len - i] = arr[H-y1-len+i][x1 + len - j];
                    arr[H-y1-len+i][x1 + len - j] = arr[H-y1-len+j][x1 + i];
                    arr[H-y1-len+j][x1 + i] = tmp;
                }
        }
        saveImage("tempImage.bmp");
        tempPath = "tempImage.bmp";

        return 0;
    }
```
# Тестирование программы.

**Запуск программы:**

![](https://sun1-91.userapi.com/VeYCkHI0ohPaapqAxSIxUndQmPDMrzBNFYF2Lw/Hrpmc48RAqs.jpg)

**Загрузка изображения:**

![](https://sun1-18.userapi.com/pCCPUTH9VSlfEs_kwOssnAvzPqvupgPjN7hO6Q/hHf2n-VI_98.jpg)


**Отрисовка квадрата:**

![](https://sun1-95.userapi.com/T4fYZ7tVAQUJqwRS5Zdp3uGTZBzS8jZK4lRt8A/PqMivDqPGTc.jpg)


**Поворот части изображения:**

![](https://sun1-19.userapi.com/LDNpd_yC0ba8kcUjTphiVZdKPnt0EnKpcVH5GQ/h2btG0bYQZ4.jpg)

**Смена rgb компоненты:**

![](https://sun1-22.userapi.com/w9TrOc3BGQLlpyzu1hq_zUYmklOk286Rvrgj-g/vQ6zgpO-8Fc.jpg)

**Информация о файле:**

![](https://sun1-28.userapi.com/Bfmeqe6TdIeW7vpLz25Hmm0UT_YTxNlUGAqvMQ/DLPtr0HfiC8.jpg)

**Сохранение файла:**

![](https://sun1-94.userapi.com/NRaPMbf5x1Q5uV9Hd7P0QgXR1CQEfSsWXtn5kA/0yGd-yywynE.jpg)



# Список использованных источников

2. https://ru.wikipedia.org/wiki/BMP
3. http://math.ivanovo.ac.ru/dalgebra/Khashin/gr/bmp/bmp.html
4. https://prog-cpp.ru/
5. https://doc.qt.io/



# Исходный код программы
     **about.h**

```

#ifndef ABOUT_H
#define ABOUT_H

#include <QDialog>

namespace Ui {
class About;
}

class About : public QDialog
{
    Q_OBJECT

public:
    explicit About(QWidget *parent = 0);
    ~About();

private:
    Ui::About *ui;
};

#endif // ABOUT_H

```
**classbmp.h**

```

#ifndef CLASSBMP_H
#define CLASSBMP_H
#include <stdio.h>
#include <iostream>
#include <cstdlib>
#include <cmath>
#include <QColor>
#include <QDebug>

using namespace std;

typedef unsigned short uint16_t;
typedef unsigned int uint32_t;

class classBmp{
    enum EBMP
    {
        IE_BMP_v1 = 40,
        IE_BMP_v2 = 52,
        IE_BMP_v3 = 56,
        IE_BMP_v4 = 108,
        IE_BMP_v5 = 124
    };
#pragma pack(push,1)

typedef struct {
    uint16_t signature;
    uint32_t filesize;
    uint16_t reserved1;
    uint16_t reserved2;
    uint32_t pixelArrOffset;
}BitmapFileHeader;

typedef struct
{
    uint32_t headerSize;
    uint32_t width;
    uint32_t height;
    uint16_t planes;
    uint16_t bitsPerPixel;
    uint32_t compression;
    uint32_t imageSize;
    uint32_t xPixelsPerMeter;
    uint32_t yPixelsPerMeter;
    uint32_t colorsInColorTable;
    uint32_t importantColorCount;
} BitmapInfoHeader;

typedef struct
{
    unsigned char b;
    unsigned char g;
    unsigned char r;
} Rgb;

#pragma pack (pop)
public:
    int x;
    int y;
    uint32_t sizeSide;
    uint32_t widthLine;
    uint32_t collorLine[3];
    bool fillSquare;
    uint32_t fillColor[3];
    BitmapFileHeader bfh;
    BitmapInfoHeader bih;
    int H;
    int W;
    uint32_t tempColorLine[3];
    uint32_t tempColorFill[3];
    Rgb **arr;
    QString fileSaved;
    QString tempPath;
    char R,G,B;



    int saveImage(const char *file);
    int loadImage(const char *file);
    int DrawSquare(uint32_t x1, uint32_t y1, uint32_t len, uint32_t widthLine1, uint32_t *arrColor, bool fill, uint32_t *fillColor);
    int rgb_comp(QString comp, int value);
    int rotate(int x1, int y1, int len, QString rotate);
};

#endif // CLASSBMP_H

```

**infopic.h**

```

#ifndef INFOPIC_H
#define INFOPIC_H

#include <QDockWidget>
#include "classbmp.h"

namespace Ui {
class infoPic;
}

class infoPic : public QDockWidget
{
    Q_OBJECT

public:
    explicit infoPic(QWidget *parent = 0);
    struct Information {
    QString name;
    QString path;
    int version;
    long size;
    int width;
    int height;
    bool isReadable;
    bool isWriteable;
    }info;
    void setInfo();

    ~infoPic();

private:
    Ui::infoPic *ui;
};

#endif // INFOPIC_H
```

**mainwindow.h**

```
#ifndef MAINWINDOW_H
#define MAINWINDOW_H

#include <QMainWindow>
#include "classbmp.h"
#include "infopic.h"
#include "about.h"
#include <QPixmap>



namespace Ui {
class MainWindow;
}

class MainWindow : public QMainWindow
{
    Q_OBJECT

public:
    classBmp *img;
    classBmp *img2;
    infoPic *info;
    About windowAbout;
    QPixmap pic;
    bool pushButtonDrawSquare;
    bool pushButtonRgbComp;
    bool pushButtonRotate;
    QPixmap image;
    int w ;
    int h;
   // RGBTemp *collor;
    explicit MainWindow(QWidget *parent = 0);
    ~MainWindow();

private slots:
    void on_actionOpen_file_triggered();

    void on_info_file_triggered();

    void on_actionAbout_triggered();

    void on_actionSave_file_triggered();

    void on_CollorDialog_clicked();

    void on_colorFill_clicked();


    void on_drawingSquare_clicked();


    void on_CordMouseX_editingFinished();

    void on_CordMouseY_editingFinished();

    void on_sizeSide_editingFinished();

    void on_WidthLine_editingFinished();

    void on_IsFill_stateChanged(int arg1);

    void on_Draw_clicked();

    void on_ApplyButtonRgb_clicked();

    void on_changeRgbComponent_clicked();

    void on_pushButton_clicked();
    bool isInteger(QString str);

    void on_rotateImageButton_clicked();


private:
    Ui::MainWindow *ui;
};

#endif // MAINWINDOW_H

```

**about.cpp**

```
#include "about.h"
#include "ui_about.h"

About::About(QWidget *parent) :
    QDialog(parent),
    ui(new Ui::About)
{
    ui->setupUi(this);
}

About::~About()
{
    delete ui;
}

```

**classbmp.cpp**

```
#include "classbmp.h"


int classBmp::loadImage(const char *file) {
    FILE *f = fopen(file, "rb");
    if (!f){
        return -2;
    }
    fread(&bfh, sizeof(BitmapFileHeader), 1, f);
    fread(&bih, sizeof(BitmapInfoHeader), 1, f);

    H = bih.height;
    W = bih.width;
    printf("%d\n",bfh.pixelArrOffset);
    if(bfh.pixelArrOffset >= 54 && bfh.pixelArrOffset < 66){

        if (W == 0 || H == 0) {

            return-3;
        }

        if (H > 10000 || W > 10000){
            return -4;
        }
        size_t padding = 0;
        if ((W * 3) % 4){
            padding = 4 - (W * 3) % 4;
        }
        arr = new Rgb *[H];
        for (int i = 0; i < H; i++) {
            arr[i] = new Rgb[W + 1];
        }
        fseek(f, long(bfh.pixelArrOffset), SEEK_SET);
        for (int i = 0; i < H; i++) {
            int j;
            for (j = 0; j < W; j++) {
                fread(&arr[i][j], sizeof(Rgb), 1, f);
            }
            if (padding)
                fread(&arr[i][j], padding, 1, f);
        }
        fclose(f);
        return 0;
    }else {
        H = 0;
        W = 0;
        printf("\nunknow format bmp\n");
        return -1;
    }

}

int classBmp::saveImage(const char *file) {


    FILE *f = fopen(file, "wb");

    fwrite(&bfh, sizeof(bfh), 1, f);
    fwrite(&bih, sizeof(bih), 1, f);
    if (W == 0 || H == 0) {

        return-2;
    }
    if (!f){

        return -1;
    }
    size_t padding = 0;
    if ((bih.width * 3) % 4){
        padding = 4 - (bih.width * 3) % 4;
    }
    fseek(f, long(bfh.pixelArrOffset), SEEK_SET);
    for (int i = 0; i < bih.height; i++) {
        int j;
        for (j = 0; j < bih.width; j++) {
            fwrite(&arr[i][j], sizeof(Rgb), 1, f);
        }
        if (padding)
            fwrite(&arr[i][j], padding, 1, f);
    }
    fclose(f);
    return 0;
}
int classBmp::DrawSquare(uint32_t x1, uint32_t y1, uint32_t len, uint32_t widthLine1, uint32_t *arrColor, bool fill, uint32_t *fillColor) {

        collorLine[0] = arrColor[0];
        collorLine[1] = arrColor[1];
        collorLine[2] = arrColor[2];

        if (fill) {
                for (int j = H - y1 - 2; j >= H - y1 - len; --j) {
                    for (int i = x1 + 1; i < x1 + len; ++i) {
                        arr[j][i].b = fillColor[0];
                        arr[j][i].g = fillColor[1];
                        arr[j][i].r = fillColor[2];
                    }
                }
            }
            for (int i = x1 - widthLine + 1; i <= x1 + len + widthLine - 1; ++i) {
                for (int j = 0; j < widthLine; ++j) {
                    arr[H - y1 + j - 1][i].r = arrColor[2];
                    arr[H - y1 + j - 1][i].g = arrColor[1];
                    arr[H - y1 + j - 1][i].b = arrColor[0];

                    arr[H - y1 - len - j - 1][i].r = arrColor[2];
                    arr[H - y1 - len - j - 1][i].g =arrColor[1];
                    arr[H - y1 - len - j - 1][i].b = arrColor[0];
                }
            }

            for (int i = H - 1 - y1 + widthLine - 1; i >= H - 1 - y1 - len - widthLine + 1; --i) {
                for (int j = 0; j < widthLine; ++j) {
                    arr[i][x1 - j].r = arrColor[2];
                    arr[i][x1 - j].g = arrColor[1];
                    arr[i][x1 - j].b = arrColor[0];

                    arr[i][x1 + len + j].r = arrColor[2];
                    arr[i][x1 + len + j].g = arrColor[1];
                    arr[i][x1 + len + j].b = arrColor[0];
                }
            }
            for (int i = 0; i < len; i++) {
                for (int j = 0; j < widthLine; j++) {
                    arr[H - y1 - i - 1][x1 + len - i - j].r = arrColor[2];
                    arr[H - y1 - i - 1][x1 + len - i - j].g = arrColor[1];
                    arr[H - y1 - i - 1][x1 + len - i - j].b = arrColor[0];

                    arr[H - y1 - i - 1][x1 + len - i + j].r = arrColor[2];
                    arr[H - y1 - i - 1][x1 + len - i + j].g = arrColor[1];
                    arr[H - y1 - i - 1][x1 + len - i + j].b = arrColor[0];

                    arr[H - y1 - len + i - 1][x1 + len - i - j].r = arrColor[2];
                    arr[H - y1 - len + i - 1][x1 + len - i - j].g = arrColor[1];
                    arr[H - y1 - len + i - 1][x1 + len - i - j].b = arrColor[0];

                    arr[H - y1 - len + i - 1][x1 + len - i + j].r = arrColor[2];
                    arr[H - y1 - len + i - 1][x1 + len - i + j].g = arrColor[1];
                    arr[H - y1 - len + i - 1][x1 + len - i + j].b = arrColor[0];
                }
            }

            saveImage("tempImage.bmp");
            tempPath = "tempImage.bmp";
        return 0;
    }
int classBmp::rgb_comp(QString comp, int value) {

            if (comp == "Red") {
                for (int i = 0; i < bih.height; i++)
                    for (int j = 0; j < bih.width; j++)
                        arr[i][j].r = value;
            } else if (comp == "Green") {
                for (int i = 0; i < bih.height; i++)
                    for (int j = 0; j < bih.width; j++)
                        arr[i][j].g = value;
            } else if (comp == "Blue") {
                for (int i = 0; i < bih.height; i++)
                    for (int j = 0; j < bih.width; j++)
                        arr[i][j].b = value;
            }
            saveImage("tempImage.bmp");
            tempPath = "tempImage.bmp";

        return 0;
    }

int classBmp::rotate(int x1, int y1, int len, QString rotate){
        if (W == 0 || H == 0) {

            return-2;
        }
        if (x1 < 0|| y1 < 0|| x1 >= W|| y1 >= H || y1  >= H - len || x1 >= W - len){

            return -1;
        }
        if (rotate == "90"){
            for (int m=0; m<3; m++)
                for (int i = 0; i<len; i++)
                    for (int j = i; j<len-i; j++){
                        Rgb tmp = arr[H-y1-i][x1 + j];
                        arr[H-y1-i][x1 + j] = arr[H-y1-j][x1 + len - i];
                        arr[H-y1-j][x1 + len - i] = arr[H-y1-len+i][x1 + len - j];
                        arr[H-y1-len+i][x1 + len - j] = arr[H-y1-len+j][x1 + i];
                        arr[H-y1-len+j][x1 + i] = tmp;
                    }
        }
        else if (rotate == "180"){
            for (int m=0; m<2; m++)
                for (int i = 0; i<len; i++)
                    for (int j = i; j<len-i; j++){
                        Rgb tmp = arr[H-y1-i][x1 + j];
                        arr[H-y1-i][x1 + j] = arr[H-y1-j][x1 + len - i];
                        arr[H-y1-j][x1 + len - i] = arr[H-y1-len+i][x1 + len - j];
                        arr[H-y1-len+i][x1 + len - j] = arr[H-y1-len+j][x1 + i];
                        arr[H-y1-len+j][x1 + i] = tmp;
                    }
        }
        else if(rotate == "270"){
            for (int i = 0; i<len; i++)
                for (int j = i; j<len-i; j++){
                    Rgb tmp = arr[H-y1-i][x1 + j];
                    arr[H-y1-i][x1 + j] = arr[H-y1-j][x1 + len - i];
                    arr[H-y1-j][x1 + len - i] = arr[H-y1-len+i][x1 + len - j];
                    arr[H-y1-len+i][x1 + len - j] = arr[H-y1-len+j][x1 + i];
                    arr[H-y1-len+j][x1 + i] = tmp;
                }
        }
        saveImage("tempImage.bmp");
        tempPath = "tempImage.bmp";

        return 0;
    }

```

**infopic.cpp**

```
#include "infopic.h"
#include "ui_infopic.h"

infoPic::infoPic(QWidget *parent) :
    QDockWidget(parent),
    ui(new Ui::infoPic)
{
    ui->setupUi(this);
}

infoPic::~infoPic()
{
    delete ui;
}
void infoPic::setInfo() {
ui->name_->setText(info.name);
ui->path_->setText(info.path);

ui->size_->setText(QString::number(info.size) + " byte");
ui->Screen_resolution->setText(QString::number(info.width) + "X" + QString::number(info.height));

ui->readable_->setText(info.isReadable ? "Есть" : "Нет");
ui->writable_->setText(info.isWriteable ? "Есть" : "Нет");
}

```

**main.cpp**

```

#include "mainwindow.h"
#include <QApplication>

int main(int argc, char *argv[])
{
    QApplication a(argc, argv);
    MainWindow w;
    w.show();
    return a.exec();
}

```

**mainwindow.cpp**

```
#include "mainwindow.h"
#include "ui_mainwindow.h"
#include <QFileDialog>
#include <QString>
#include <QMessageBox>
#include <QColorDialog>
#include <QColor>
#include <qdebug.h>

MainWindow::MainWindow(QWidget *parent) :
    QMainWindow(parent),
    ui(new Ui::MainWindow)
{
    ui->setupUi(this);
    img = new classBmp();
    info = new infoPic();
    pushButtonDrawSquare = 1;
    pushButtonRgbComp = 1;
    pushButtonRotate = 1;
    ui->MenuSquare->hide();
    ui->RgbCompBox->hide();
    ui->RotateMenu->hide();





}

MainWindow::~MainWindow()
{
    delete ui;
    remove("C:\\Users\\niki_\\Desktop\\Proga 2sem\\lab\\Jerusalimov_Nikita_lb2\\untitled8\\tempImage.bmp");
    free(info);
    for (int i = 0; i < img->H; i++) {
        free(img->arr[i]);
    }
    free(img->arr);
    free(img);
}
bool MainWindow::isInteger(QString str){
    int count = 0;
    for (int i =0;i<str.size();i++)
    {
         if(str[i].isDigit()){
             ++count;
         }
    }
    if(str.size() == count){
        return true;
    }
    return false;
}
void MainWindow::on_actionOpen_file_triggered()
{
    QString filePath = QFileDialog::getOpenFileName(nullptr, "Choise picture bmp", "/home", "*.bmp");
    img->fileSaved = filePath;

    switch(img->loadImage(filePath.toLocal8Bit().constData())){
        case -1:
        QMessageBox::critical(this, "Error version", "This version of bmp image is not supported.");
        img->H = 0;
        img->W = 0;
        return;
    case -2:
        QMessageBox::critical(this, "Error path", "Wrong path, can't find file.");
        img->H = 0;
        img->W = 0;
        return;
    case -3:
        QMessageBox::critical(this, "Error picture", "Blank picture.");
        img->H = 0;
        img->W = 0;
        return;
    case -4:
        QMessageBox::critical(this, "Error size", "File size must not exceed 10000x10000 pixels");
        img->H = 0;
        img->W = 0;
        return;
    default:
        info->info.name = QFileInfo(filePath).baseName();
        info->info.path = QFileInfo(filePath).path() + "/" + info->info.name +".bmp";
        break;
    }
    info->info.size = img->bfh.filesize;
    info->info.width = img->bih.width;
    info->info.height = img->bih.height;
    info->info.isReadable = QFileInfo(filePath).isReadable();
    info->info.isWriteable = QFileInfo(filePath).isWritable();
    image = filePath;
    w =  ui->windowOfPic->width();
    h =  ui->windowOfPic->height();
    ui->windowOfPic->setPixmap(image.scaled(w,h, Qt::KeepAspectRatio));

}

void MainWindow::on_info_file_triggered()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To view information about an image, upload it.");
    return;
    }


    info->setInfo();
    info->show();

}


void MainWindow::on_actionAbout_triggered()
{
     windowAbout.show();
}

void MainWindow::on_actionSave_file_triggered()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To save image, upload it.");
    return;
    }

    QString filePath = QFileDialog::getSaveFileName(nullptr, "Choise picture bmp", "/home", "*.bmp");

    switch(img->saveImage(filePath.toLocal8Bit().constData())){
        case -1:
        QMessageBox::critical(this, "Error", "Unable to save blank image");
        return;
    case -2:
        QMessageBox::critical(this, "Error path", "The save path was entered incorrectly, try again.");
        return;
    default:
        info->info.name = QFileInfo(filePath).baseName();
        info->info.path = QFileInfo(filePath).path() + "/" + info->info.name +".bmp";
        break;
    }

}


void MainWindow::on_CollorDialog_clicked()
{
    QColor color = QColorDialog::getColor(Qt::black, this,"Choose color");
    if(color.isValid()){
        img->tempColorLine[0] = color.blue();
        img->tempColorLine[1] = color.green();
        img->tempColorLine[2] = color.red();
    }
}

void MainWindow::on_colorFill_clicked()
{

    QColor color = QColorDialog::getColor(Qt::black, this,"Choose color");
    if(color.isValid()){
        img->tempColorFill[0] = color.blue();
        img->tempColorFill[1] = color.green();
        img->tempColorFill[2] = color.red();
    }
}




void MainWindow::on_drawingSquare_clicked()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To draw a square on the image, upload it.");
    return;
    }
    if(!pushButtonDrawSquare){
         ui->MenuSquare->hide();
         pushButtonDrawSquare = 1;
    }else{
        pushButtonDrawSquare = 0;
        ui->MenuSquare->show();
    }
}

void MainWindow::on_CordMouseX_editingFinished()
{
    QString cordx = ui->CordMouseX->text();

    if(isInteger(cordx)){
        if(img->W > cordx.toInt()){
            img->x = cordx.toInt();

        }else {
            QMessageBox::critical(this, "Error", "Selected area goes beyond the pictures, try again.");
            return;
        }
    }else {
        QMessageBox::critical(this, "Error", "You must enter an integer.\n In field X.");
        return;
    }
}

void MainWindow::on_CordMouseY_editingFinished()
{
    QString cordy = ui->CordMouseY->text();

    if(isInteger(cordy)){
        if(img->H > cordy.toInt()){
            img->y = cordy.toInt();

        }else {
            QMessageBox::critical(this, "Error", "Selected area goes beyond the pictures, try again.");
            return;
        }

    }else {
        QMessageBox::critical(this, "Error", "You must enter an integer.\n In field Y.");
        return;
    }
}

void MainWindow::on_sizeSide_editingFinished()
{
    QString lenSide = ui->sizeSide->text();

    if(isInteger(lenSide)){
        if(lenSide.toInt() == 0){
            QMessageBox::critical(this, "Error", "Len side cannot be zero");
            return;
        }
            img->sizeSide = lenSide.toInt();

    }else {
        QMessageBox::critical(this, "Error", "You must enter an integer.\n In field Len side.");
        return;
    }
}

void MainWindow::on_WidthLine_editingFinished()
{
    QString widthLine = ui->WidthLine->text();

    if(isInteger(widthLine)){
        if(widthLine.toInt() == 0){
            QMessageBox::critical(this, "Error", "Line width cannot be zero");
            return;
        }
            img->widthLine = widthLine.toInt();

    }else {
        QMessageBox::critical(this, "Error", "You must enter an integer.\n In field Width line.");
        return;
    }
}

void MainWindow::on_IsFill_stateChanged(int arg1)
{
    if(ui->IsFill->isChecked()){
        img->fillSquare = 1;
        qDebug() << img->fillSquare;
    }else img->fillSquare = 0;
}

void MainWindow::on_Draw_clicked()
{
    if(img->sizeSide ==0||img->widthLine == 0){
        QMessageBox::critical(this, "Error", "You must enter an integer greater than zero in the line Len or line width.");
        return;
    }
    if(img->x < 0|| img->y < 0|| img->x >= img->W|| img->y >= img->H || img->y  >= img->H - img->sizeSide || img->x >= img->W - img->sizeSide||img->x < img->widthLine - 1 || img->y  <  img->widthLine - 1 || img->x  > img->W - img->widthLine + 1 || img->y  > img->H - img->widthLine + 1 - img->widthLine + 1) {
        QMessageBox::critical(this, "Draw eror", "Selected area goes beyond the pictures, try again.");
        return;

    }


    img->DrawSquare(img->x,img->y,img->sizeSide,img->widthLine,img->tempColorLine,img->fillSquare, img->tempColorFill);
    image = img->tempPath;
    w =  ui->windowOfPic->width();
    h =  ui->windowOfPic->height();
    ui->windowOfPic->setPixmap(image.scaled(w,h, Qt::KeepAspectRatio));
}





void MainWindow::on_ApplyButtonRgb_clicked()
{
    QString check = ui->comboBox->currentText();
     QString cmp = ui->comp->text();

    if(!isInteger(cmp)){
        QMessageBox::critical(this, "Error", "You must enter an integer between 0 and 255.");
        return;
    }

    if(check == "") return;
        img->rgb_comp(check,cmp.toInt());
        image = img->tempPath;
        w =  ui->windowOfPic->width();
        h =  ui->windowOfPic->height();
        ui->windowOfPic->setPixmap(image.scaled(w,h, Qt::KeepAspectRatio));

}



void MainWindow::on_changeRgbComponent_clicked()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To change the rgb component in the image, upload image.");
    return;
    }
    if(!pushButtonRgbComp){
         ui->RgbCompBox->hide();
         pushButtonRgbComp = 1;
    }else{
        pushButtonRgbComp = 0;
        ui->RgbCompBox->show();
    }
}





void MainWindow::on_pushButton_clicked()
{
    QString check = ui->SelectGrad->currentText();
     QString X = ui->RotateX->text();
     QString Y = ui->RotateY->text();
     QString Len = ui->RotateLen->text();
     if(isInteger(X)&&isInteger(Y)&&isInteger(Len)){
         if(X.toInt() == 0||Y.toInt() == 0||Len.toInt() == 0){
             QMessageBox::critical(this, "Error", "You must enter an integer greater than 0");
             return;
         }
         if(Len.toInt() ==0){
             QMessageBox::critical(this, "Error", "You must enter an integer greater than zero in the line Len.");
             return;
         }
         if(X.toInt() < 0|| Y.toInt() < 0|| X.toInt() >= img->W|| Y.toInt() >= img->H || Y.toInt()  >= img->H - Len.toInt() || X.toInt() >= img->W - Len.toInt()) {
             QMessageBox::critical(this, "Draw error", "Selected area goes beyond the pictures, try again.");
             return;

         }
         img->rotate(X.toInt(),Y.toInt(),Len.toInt(),check);
         image = img->tempPath;
         w =  ui->windowOfPic->width();
         h =  ui->windowOfPic->height();
         ui->windowOfPic->setPixmap(image.scaled(w,h, Qt::KeepAspectRatio));
     }else{
         QMessageBox::critical(this, "Error", "You must enter an integer.");
         return;
     }
}

void MainWindow::on_rotateImageButton_clicked()
{
    if (img->W == 0 || img->H == 0) {
    QMessageBox::critical(this, "Error", "To rotate the image, upload image.");
    return;
    }


    if(!pushButtonRotate){
         ui->RotateMenu->hide();
         pushButtonRotate = 1;
    }else{
        pushButtonRotate = 0;
        ui->RotateMenu->show();
    }
}


```
