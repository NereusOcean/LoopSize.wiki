### ВВЕДЕНИЕ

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

# 2.7 Слот обработки нажатия на кнопку меню отрисовки квадрата on_drawingSquare_clicked()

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

# 2.8 Слот обработки нажатия на кнопку отрисовки квадрата on_Draw_clicked()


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
# 2.8 Слот обработки нажатия на кнопку поворота части изображения on_pushButton_clicked()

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

# 2.9 Слот обработки нажатия на кнопку меню поворота части изображения on_rotateImageButton_clicked()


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