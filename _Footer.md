АННОТАЦИЯ
В данной работе была создана программа, для работы с файламиизображениями формата bmp. Был разработан GUI для загрузки/сохранения
файлов, для рисования квадрата с диагоналями, окружности, поворота части
изображения, настройки rgb-компонента, отображения полной информации об
изображении и файле, а также справкой, поясняющей работу прогрыммы.
SUMMARY
In this paper, a program was created to work with image files in bmp format. A GUI
was developed for loading / saving files, drawing a square, circle, rotate image, rgbfilter setting, presenting complete information about the image and data, as well as a
reference, explaining the work of the program.
СОДЕРЖАНИЕ
Введение................................................................................................................................1
Цель и условие работы.........................................................................................................1
1.Функция Main()..................................................................................................................3
2. Функции класса MainWindow..........................................................................................3
 2.1 Конструктор класса MainWindow()..........................................................................3
 2.2 Слот обработки загрузки изображения on_open_triggered().....................................3
 2.3 Слот обработки сохранения изображения on_save_triggered() ................................5
 2.4 Слот обработки изменения размера изображения on_rgbcomp_clicked()..............6
 2.5 Слот selection()...............................................................................................................6
 2.6 Слот обработки нажатия на кнопку рисования окружности
on_draw_Circle_clicked()...........................................................................................................9
 2.7 Слот обработки нажатия на кнопку отрисовки квадрата on_draw_Square_clicked()
.................................................................................................................................................9
 2.8 Слот обработки нажатия на кнопку поворота части изображения
on_rotate_clicked().....................................................................................................................10
 2.9 Слот обработки ввывода информации on_info_triggered()........................................11
 2.10 Слот обработки вывода справки void on_reference_triggered()...............................11
3. Функции класса Image..........................................................................................................12
 3.1 Функция загрузки изображения loadImage()..............................................................12
 3.2 Функция сохранения изображения saveImage() .......................................................13
 3.3 Функция получения пиксельной карты getPixmap() ................................................13
 3.4 Функция rgb-компонента rgb_comp().........................................................................14
 3.5 Функция отрисовки квадрата с диагоналями drawSquare()......................................14
 3.6 Функция поворота части изображения rotate()..........................................................16
4.Функции класса MyGraphicView..........................................................................................17
 4.1 Конструктор класса MyGraphicView() .......................................................................17
 4.2 Слот нажатия на кнопку мыши mousePressEvent(QMouseEvent* event) ...............17
 4.3 Слот прекращения нажатия кнопки мыши mouseReleaseEvent(QMouseEvent*
event)...........................................................................................................................................17
 4.4 Слот движения мыши mouseMoveEvent(QMouseEvent *event) ............................18
 4.5 Функция обновления сцены update(QPixmap pixmap)..........................................19
 4.6 Функция удаления элементов из группы
deleteItemsFromGroup(QGraphicsItemGroup *group).........................................................20
5.Функции класса Info..........................................................................................................20
 5.1 Функция вывода информации об изображении setInfo()......................................20
6.Функции класса RGB_window..........................................................................................21
 6.1 Функция обработки слота нажатия на кнопку «ок» on_ok_clicked()...................21
 6.2 Функция получения компонента требуемого для изменения comp()..................21
 6.3 Функции получения значения get_value()..............................................................21
Тестирование программы.....................................................................................................22
Заключение............................................................................................................................24
Список использованных источников..................................................................................25
Исходный код программы....................................................................................................26
ВВЕДЕНИЕ
Приложение написано на языке С++ с использованием фреймворка Qt. Для
работы с файлом bmp был создан класс Bmp, алгоритмы для обработки bmpизображения были написаны на базе использования средств Qt.
Цель и условие работы.
Программа должна реализовывать весь следующий функционал по обработке
bmp-файла
Общие сведения
 24 бита на цвет
 без сжатия
 файл всегда соответствует формату BMP (но стоит помнить, что версий у
формата несколько)
 обратите внимание на выравнивание; мусорные данные, если их
необходимо дописать в файл для выравнивания, должны быть нулями.
 обратите внимание на порядок записи пикселей
 все поля стандартных BMP заголовков в выходном файле должны иметь
те же значения что и во входном (разумеется кроме тех, которые должны
быть изменены).
Программа должна реализовывать весь следующий функционал по
обработке bmp
файла:
1. Рисование квадрата с диагоналями. Квадрат определяется:
 Координатами левого верхнего угла
 Размером стороны
 Толщиной линий
 Цветом линий
 Может быть залит или нет (диагонали располагаются “поверх”
заливки)
 Цветом которым он залит, если пользователем выбран залитый
2. Фильтр rgb-компонент. Этот инструмент должен позволять для всего
изображения либо установить в 0 либо установить в 255 значение
заданной компоненты. Функционал определяется
 Какую компоненту требуется изменить
 В какой значение ее требуется изменить
3. Поворот изображения (части) на 90/180/270 градусов. Функционал
определяется
 Координатами левого верхнего угла области
 Координатами правого нижнего угла области
 Углом поворота
4. Рисование окружности. Окружность определяется:
1
 либо координатами левого верхнего и правого нижнего угла
квадрата, в который она вписана, либо координатами ее центра и
радиусом
 толщиной линии окружности
 цветом линии окружности
 окружность может быть залитой или нет
 цветом которым залита сама окружность, если пользователем
выбрана залитая окружность
2
1.Функция Main().
 В функции main() создается экземпляр класса MainWindow. Далее
запускается метод exec().
int main(int argc, char *argv[])
{
 QApplication a(argc, argv);
 MainWindow w;
 w.show();
 return a.exec();
}
2.1 Конструктор класса MainWindow()
MainWindow::MainWindow(QWidget *parent);
В конструкторе класса MainWindow инициализируются указатели на
экземпляры классов Image, MyGraphicView, RGB_window, Reference, Info. Также
обрабатывается сигнал selection() экземпляра класса MyGraphicView и
запускается слот selection().
MainWindow::MainWindow(QWidget *parent) :
QMainWindow(parent),
ui(new Ui::MainWindow)
{
ui->setupUi(this);
img = new Image();
picture = new MyGraphicView();
reference = new Reference();
info = new Info();
rgb_window = new RGB_window();
bool succ = connect(picture, SIGNAL(selection()), this,
SLOT(selection())); Q_ASSERT(succ);
}
2.2 Слот обработки загрузки изображения on_open_triggered()
void MainWindow::on_open_triggered()
В слоте вызывается функция QFileDialog::getOpenFileName(), которая
отображает окно выбора пути для загрузки изображения. После этого
3
запускается функция loadImage() класса Image, которая возвращает номер
ошибки. Если в ходе выполнения функции loadImage() возникают ошибки, то
запускается функция QMessageBox::critical(), которая выводит окно с ошибкой.
Если ошибку в ходе выполнения функций не обнаружилось, то происходит
дальнейшая проверка на версию bmp файла, в случае успешной проверки -
изображение функцией update() класса MyGraphicView загружается на сцену и
функцией addWidget() добавляется к виджету. В конце работы функция
заполняет структуру information класса Info сведениями об изображении.
void MainWindow::on_open_triggered()
{
QString str = QFileDialog::getOpenFileName(nullptr, "Выберите файл для
открытия", "/home/user", "*.bmp");
if (str == nullptr) return;
button_pressed = 0;
picture->button_pressed = 0;
switch (img->loadImage(str.toLocal8Bit().constData()))
{ case ALL_OK:
picture->height = img->bih.height;
picture->width = img->bih.width;
info->info.name = QFileInfo(str).baseName(); info->info.path =
QFileInfo(str).path() + "/" + info->info.name + ".bmp"; switch(img-
>bih.size){
case CORE:
img->bih.height = 0;
img->bih.width = 0;
QMessageBox::critical(this, "Ошибка", "Версия CORE bmp изображения
не поддерживается.");
return;
case V3:
info->info.version = 3;
break;
case V4:
info->info.version = 4;
break;
case V5:
info->info.version = 5;
break;
default:
img->bih.height = 0;
img->bih.width = 0;
QMessageBox::critical(this, "Ошибка", "Некорректный заголовок у bmp
файла"); return;
}
info->info.size = img->bfh.size;
info->info.width = img->bih.width; info-
>info.height = img->bih.height; info4
>info.isReadable = QFileInfo(str).isReadable();
info->info.isWriteable =
QFileInfo(str).isWritable(); picture->update(img-
>getPixmap()); ui->gridLayout-
>addWidget(picture);
return;
case LOAD_ERR:
img->bih.height = 0;
img->bih.width = 0;
QMessageBox::critical(this, "Ошибка", "Возникла ошибка при открытии
файла"); return;
case BIG_IMG:
img->bih.height = 0;
img->bih.width = 0;
QMessageBox::critical(this, "Ошибка", "Размер изображения не должен
превышать 10000х10000 пикселей");
return;
}
}
2.3 Слот обработки сохранения изображения on_save_triggered()
void MainWindow::on_save_triggered()
В слоте вызывается функция QFileDialog::getSaveFileName(), которая
отображает окно выбора пути для сохранения изображения. После этого
запускается функция saveImage() класса Image, которая возвращает номер
ошибки. Если во время сохранения изображения происходит ошибка, то
запускается функция QMessageBox::critical(), которая выводит окно с ошибкой.
void MainWindow::on_save_triggered()
{
if (img->bih.width == 0 || img->bih.height == 0) {
QMessageBox::critical(this, "Ошибка", "Невозможно сохранить пустое
изображение"); return;
}
button_pressed = 0;
picture->button_pressed = 0;
QString str = QFileDialog::getSaveFileName(nullptr, "Выберите папку для
сохранения", "/home/user", "*.bmp");
if (str == nullptr) return;
switch (img->saveImage((str +
".bmp").toLocal8Bit().constData())) { case ALL_OK:
return;
5
case SAVE_ERR:
QMessageBox::critical(this, "Ошибка", "Возникла ошибка при сохранении
файла"); return;
}
}
2.4 Слот обработки нажатие на кнопку rgb-фильтра
on_rgbcomp_clicked()
void MainWindow::on_rgbcomp_clicked()
В слоте вызывается метод exec у экземпляра класса RGB_window, в ходе
вызова метода появляется окно с выбором значения компонента и самого
компонента, получив значения, передаём в функцию rgb_comp экземпляра
класса Image, после обновляем сцену с помощью метода update класса
MyGraphicView и помещается на виджет функцией addWidget.
void MainWindow::on_rgbcomp_clicked() {
if (img->bih.width == 0 || img->bih.height == 0) {
QMessageBox::critical(this, "Ошибка", "Перед использованием функций откройте Ошибка"Ошибка", "Перед использованием функций откройте , "Ошибка", "Перед использованием функций откройте Перед использованием функций откройте
изображение"Ошибка", "Перед использованием функций откройте );
return;
}
button_pressed = 0;
picture->button_pressed = 0;
rgb_window->exec();
if (rgb_window->_close) return;
rgb_window->_close = 1;
int comp = rgb_window->comp();
int value = rgb_window->get_value();
img->rgb_comp(comp, value);
picture->update(img->getPixmap());
}
2.5 Слот selection()
void MainWindow::selection();
Если при вызове слота были нажаты кнопки отрисовки квадрата, отрисовки
окружности или поворота части изображения, то вызываются функции
drawSquare(), drawCirle() или rotate() класса Image соответственно. После чего
сцена класса MyGraphicView также обновляется функцией update() и
помещается на виджет функцией addWidget().
6
Если во время выполнения слота возникает ошибка, связанная с некорректно
введенными координатами, то выполняется функция QMessageBox::critical(),
которая выводит в окне пользователю характер ошибки.
void MainWindow::selection() {
 switch (button_pressed) {
 case CIRCLE: {
 if (picture->coord.x < 0 || picture->coord.y < 0 || picture->coord.x >= img->bih.width ||
picture->coord.y >= img->bih.height || picture->c_end.x < 0 || picture->c_end.y < 0 || picture-
>c_end.x >= img->bih.width || picture->c_end.y >= img->bih.height){
 QMessageBox::critical(this, "Ошибка", "Выделенная область выходит за пределы
рисунка, попробуйте снова");
 button_pressed = 0;
 return;
 }
 int thick = ui->thick->value();
 if (picture->coord.x - thick + 1 < 0 || picture->coord.y - thick + 1 < 0 || picture->coord.x +
thick - 1 > img->bih.width || picture->coord.y + thick - 1 > img->bih.height || picture->c_end.x -
thick + 1 < 0 || picture->c_end.y - thick + 1 < 0 || picture->c_end.x + thick - 1 > img->bih.width ||
picture->c_end.y + thick - 1 > img->bih.height) {
 QMessageBox::critical(this, "Ошибка", "Выделенная область выходит за пределы
рисунка, попробуйте снова");
 button_pressed = 0;
 return;
 }
 QPoint point1(picture->coord.x, picture->coord.y);
 QPoint point2(picture->c_end.x, picture->c_end.y);
 img->drawCircle(point1.x(), point1.y(), abs(point2.x() - point1.x())/2, thick, color, check,
fcolor);
 picture->update(img->getPixmap());
 check = false;
 button_pressed = 0;
 return;
 }
 case SQUARE: {
 if (picture->coord.x < 0 || picture->coord.y < 0 || picture->coord.x >= img->bih.width ||
picture->coord.y >= img->bih.height || picture->c_end.x < 0 || picture->c_end.y < 0 || picture-
>c_end.x >= img->bih.width || picture->c_end.y >= img->bih.height){
 QMessageBox::critical(this, "Ошибка", "Выделенная область выходит за пределы
рисунка, попробуйте снова");
 button_pressed = 0;
 return;
 }
 int thick = ui->thick->value();
 if (picture->coord.x - thick + 1 < 0 || picture->coord.y - thick + 1 < 0 || picture->coord.x +
thick - 1 > img->bih.width || picture->coord.y + thick - 1 > img->bih.height || picture->c_end.x -
thick + 1 < 0 || picture->c_end.y - thick + 1 < 0 || picture->c_end.x + thick - 1 > img->bih.width ||
picture->c_end.y + thick - 1 > img->bih.height) {
7
 QMessageBox::critical(this, "Ошибка", "Выделенная область выходит за пределы
рисунка, попробуйте снова");
 button_pressed = 0;
 return;
 }
 QPoint point1(picture->coord.x, picture->coord.y);
 QPoint point2(picture->c_end.x, picture->c_end.y);
 img->drawSquare(point1.x() > point2.x() ? point2.x() : point1.x(), point1.y() > point2.y() ?
point2.y() : point1.y(), abs(point2.x() - point1.x()), thick, color, check, fcolor);
 picture->update(img->getPixmap());
 check = false;
 button_pressed = 0;
 return;
 }
 case ROTATE: {
 if (picture->coord.x < 0 || picture->coord.y < 0 || picture->coord.x >= img->bih.width ||
picture->coord.y >= img->bih.height || picture->c_end.x < 0 || picture->c_end.y < 0 || picture-
>c_end.x >= img->bih.width || picture->c_end.y >= img->bih.height){
 QMessageBox::critical(this, "Ошибка", "Выделенная область выходит за пределы
рисунка, попробуйте снова");
 button_pressed = 0;
 return;
 }
 int thick = ui->thick->value();
 if (picture->coord.x - thick + 1 < 0 || picture->coord.y - thick + 1 < 0 || picture->coord.x +
thick - 1 > img->bih.width || picture->coord.y + thick - 1 > img->bih.height || picture->c_end.x -
thick + 1 < 0 || picture->c_end.y - thick + 1 < 0 || picture->c_end.x + thick - 1 > img->bih.width ||
picture->c_end.y + thick - 1 > img->bih.height) {
 QMessageBox::critical(this, "Ошибка", "Выделенная область выходит за пределы
рисунка, попробуйте снова");
 button_pressed = 0;
 return;
 }
 QPoint point1(picture->coord.x, picture->coord.y);
 QPoint point2(picture->c_end.x, picture->c_end.y);
 img->rotate(point1.x() > point2.x() ? point2.x() : point1.x(), point1.y() > point2.y() ?
point2.y() : point1.y(), abs(point2.x() - point1.x()), ui->rotate90->isChecked(), ui->rotate180-
>isChecked());
 picture->update(img->getPixmap());
 button_pressed = 0;
 return;
 }
 }
}
2.6 Слот обработки нажатия на кнопку рисования
окружности on_draw_Circle_clicked()
8
void MainWindow::on_draw_Circle_clicked()
Если на момент нажатия на кнопку изображение не было загружено, то
выполняется функция QMessageBox::critical(), которая выводит пользователю
сообщение об ошибке. Далее идет проверка на то, необходима ли заливка
изображения и вызывается функция QColorDialog::getColor, для получения цвета
контура и заливки, затем переменным button_pressed классов MainWindow и
MyGraphicView присваивается значение макроса CIRCLE.
void MainWindow::on_draw_Circle_clicked()
{
 if (img->bih.width == 0 || img->bih.height == 0) {
 QMessageBox::critical(this, "Ошибка", "Перед использованием функций откройте
изображение");
 return;
 }
 button_pressed = 0;
 picture->button_pressed = 0;
 color = QColorDialog::getColor(Qt::white, this, "Выберите цвет контура");
 if (!color.isValid()) return;
 check = ui->isFill->isChecked();
 if (check) {
 fcolor = QColorDialog::getColor(Qt::white, this, "Выберите цвет заливки");
 if (!fcolor.isValid()) return;
 }
 picture->color = color;
 picture->thick = ui->thick->value();
 button_pressed = CIRCLE;
 picture->button_pressed = CIRCLE;
}
2.7 Слот обработки нажатия на кнопку отрисовки квадрата
on_draw_Square_clicked()
void MainWindow::on_draw_Square_clicked();
Если на момент нажатия на кнопку изображение не было загружено, то
выполняется функция QMessageBox::critical(), которая выводит пользователю
сообщение об ошибке. Далее идет проверка на то, необходима ли заливка
изображения и вызывается функция QColorDialog::getColor, для получения цвета
9
контура и заливки, затем переменным button_pressed классов MainWindow и
MyGraphicView присваивается значение макроса SQUARE.
void MainWindow::on_draw_Square_clicked() {
if (img->bih.width == 0 || img->bih.height == 0) {
QMessageBox::critical(this, "Ошибка", "Перед использованием функций откройте
изображение");
return;
}
button_pressed = 0;
picture->button_pressed = 0;
color = QColorDialog::getColor(Qt::white, this, "Выберите цвет контура");
if (!color.isValid()) return;
check = ui->isFill->isChecked();
if (check) {
fcolor = QColorDialog::getColor(Qt::white, this, "Выберите цвет
заливки"); if (!fcolor.isValid()) return;
}
picture->color = color;
picture->thick = ui->thick->value();
button_pressed = SQUARE;
picture->button_pressed = SQUARE;
}
2.8 Слот обработки нажатия на кнопку поворота части
изображения on_rotate_clicked()
void MainWindow::on_rotate_clicked();
Если на момент нажатия на кнопку изображение не было загружено, то
выполняется функция QMessageBox::critical(), которая выводит
пользователю сообщение об ошибке. Далее с помощью функции
QColorDialog::getColor() переменной color присваивается значение цвета,
выбранного пользователем в окне. Далее запускается метод экземпляра
img класса Image edit_often_color и обновляется сцена с помощью метода
update.
void MainWindow::on_rotate_clicked() {
 if (img->bih.width == 0 || img->bih.height == 0) {
 QMessageBox::critical(this, "Ошибка", "Перед использованием функций откройте
изображение");
 return;
 }
 button_pressed = ROTATE;
 picture->button_pressed = ROTATE;
10
}
2.9 Слот обработки вывода информации on_info_triggered()
void MainWindow::on_info_triggered()
Если на момент нажатия на кнопку изображение не было загружено, то
выполняется функция QMessageBox::critical(), которая выводит пользователю
сообщение об ошибке.После этого вызывается функция setInfo класса Info.
void MainWindow::on_info_triggered() {
if (img->bih.width == 0 || img->bih.height == 0) {
QMessageBox::critical(this, "Ошибка", "Чтобы просмотреть информацию об
изображении
- загрузите его"); return;
}
button_pressed = 0;
picture->button_pressed = 0;
info->setInfo();
info->exec();
}
2.10 Слот обработки вывода справки void on_reference_triggered()
void MainWindow::on_reference_triggered();
Если на момент нажатия на кнопку изображение не было загружено, то
выполняется функция QMessageBox::critical(), которая выводит пользователю
сообщение об ошибке, затем переменным button_pressed классов
MainWindow и MyGraphicView присваивается значение макроса
CHPARTS.
void MainWindow::on_ reference_triggered() {
button_pressed = 0;
picture->button_pressed = 0;
reference->show();
}
11
Функции класса Image
3.1 Функция загрузки изображения loadImage()
int Image::loadImage(const char *file);
Функция принимает указатель на строку, являющуюся путем к файлу,
который нужно открыть. Функцией fopen() открывает файл для считывания, а
функцией fread() осуществляется считывание структур BITMAPFILEHEADER и
BITMAPINFO. Далее под массив rgb выделяется память функцией new RGB*[].
В помощью вложенного цикла for и функции fread() считывается каждый
пиксель изображения и помещается в массив rgb. Возвращаемым значением
является -1 или -2, в случае возникновения ошибки при считывании или 0, если
ошибок не было.
int Image::loadImage(const char *file) {
FILE* f = fopen(file, "rb");
if (!f)
return -1;
fread(&bfh, sizeof(bfh), 1, f);
fread(&bih, sizeof(bih), 1, f);
if (bih.height > 10000 || bih.width > 10000)
return -2;
size_t padding = 0;
if ((bih.width*3) % 4)
padding = 4 - (bih.width*3) % 4;
rgb = new RGB* [bih.height];
for (int i = 0; i < bih.height; i++){
rgb[i] = new RGB[bih.width + 1];
}
fseek(f, long(bfh.bfOffBits), SEEK_SET);
for (int i = 0; i < bih.height; i++) {
int j;
for (j = 0; j < bih.width; j++){
fread(&rgb[i][j], sizeof(RGB), 1, f);
}
if (padding)
fread(&rgb[i][j], padding, 1, f);
}
fclose(f);
return 0;
}
12
3.2 Функция сохранения изображения saveImage()
int Image::saveImage(const char* file);
Функция принимает указатель на строку, являющуюся путем к файлу для
сохранения. Функцией fopen() открывает файл для записи, а функцией fwrite()
осуществляется запись в файл структур BITMAPFILEHEADER и BITMAPINFO.
В помощью вложенного цикла for и функции fwrite() каждый пиксель
изображения из массива rgb записывается в файл. Возвращаемым значением
является -1, в случае возникновения ошибки при считывании или 0, если ошибок
не было.
int Image::saveImage(const char* file) {
FILE* f = fopen(file, "wb");
if (!f)
return -1;
fwrite(&bfh, sizeof(bfh), 1, f);
fwrite(&bih, sizeof(bih), 1, f);
size_t padding = 0;
if ((bih.width*3) % 4)
padding = 4 - (bih.width*3) % 4;
fseek(f, long(bfh.bfOffBits), SEEK_SET);
for (int i = 0; i < bih.height; i++) {
int j;
for (j = 0; j < bih.width; j++){
fwrite(&rgb[i][j], sizeof(RGB), 1, f);
}
if (padding)
fwrite(&rgb[i][j], padding, 1, f);
}
fclose(f);
return 0;
}
3.3 Функция получения пиксельной карты getPixmap()
QPixmap Image::getPixmap();
Создается указатель на экземпляр класса QImage *image и объявляется
переменная pixel типа QColor. С помощью вложенного цикла for
определяются цветовые компоненты пикселя pixel и функцией setPixel()
устанавливаются в переменную *image. Далее функция getPixmap()
возвращает пиксельную карту изображения, используя функцию
fromImage().
QPixmap Image::getPixmap(){
13
QImage *image = new QImage(bih.biWidth, bih.biHeight, QImage::Format_RGB16);
QColor pixel;
for (int i = bih.biHeight - 1; i >= 0; i--) {
for (int j = 0; j < bih.biWidth; j++) {
pixel.setRed(rgb[i][j].red);
pixel.setGreen(rgb[i][j].green);
pixel.setBlue(rgb[i][j].blue);
image->setPixel(j, bih.biHeight - i - 1, pixel.rgb());
}
}
return QPixmap::fromImage(*image);
}
3.4 Функция rgb-компонента rgb_comp()
int Image::rgb_comp(int comp, int value);
Функция принимает значение компоненты, которую необходимо изменить,
и саму компоненту. Затем устанавливает значение данной компоненты в 0 или
255 для всего изображения.
int Image::rgb_comp(int comp, int value) {
if (comp == R) {
for (int i = 0; i < bih.height; i++)
for (int j = 0; j < bih.width; j++)
rgb[i][j].red = uchar(value);
} else if (comp == G) {
for (int i = 0; i < bih.height; i++)
for (int j = 0; j < bih.width; j++)
rgb[i][j].green = uchar(value);
} else if (comp == B) {
for (int i = 0; i < bih.height; i++)
for (int j = 0; j < bih.width; j++)
rgb[i][j].blue = uchar(value);
}
return 0;
}
3.5 Функция отрисовки квадрата с диагоналями drawSquare()
int Image::drawSquare(int x, int y, int len, int thick, QColor color, bool fill,
QColor fcolor);
Функция принимает координаты левого верхнего угла, толщину линий,
цвет, флаг на заливку и цвет заливки. С помощью вложенных циклов for
отрисовываются сначала горизонтальные линии, затем вертикальные и
диагонали. После проверяется: установлен ли флаг на заливку, если да, то
квадрат заливается цветом fcolor.
14
int Image::drawSquare(int x, int y, int len, int thick, QColor color, bool fill, QColor fcolor) {
 if (fill) {
 for (int j = bih.height - y - 2; j >= bih.height - y - len; j--)
 for (int i = x + 1; i < x + len; i++) {
 rgb[j][i].red = uchar(fcolor.red());
 rgb[j][i].green = uchar(fcolor.green());
 rgb[j][i].blue = uchar(fcolor.blue());
 }
 }
 for (int i = x - thick + 1; i <= x + len + thick - 1; i++)
 for (int j = 0; j < thick; j++) {
 rgb[bih.height - y + j - 1][i].red = uchar(color.red());
 rgb[bih.height - y + j - 1][i].green = uchar(color.green());
 rgb[bih.height - y + j - 1][i].blue = uchar(color.blue());
 rgb[bih.height - y - len - j - 1][i].red = uchar(color.red());
 rgb[bih.height - y - len - j - 1][i].green = uchar(color.green());
 rgb[bih.height - y - len - j - 1][i].blue = uchar(color.blue());
 }
 for (int i = bih.height - 1 - y + thick - 1; i >= bih.height - 1 - y - len - thick + 1; i--)
 for (int j = 0; j < thick; j++) {
 rgb[i][x - j].red = uchar(color.red());
 rgb[i][x - j].green = uchar(color.green());
 rgb[i][x - j].blue = uchar(color.blue());
 rgb[i][x + len + j].red = uchar(color.red());
 rgb[i][x + len + j].green = uchar(color.green());
 rgb[i][x + len + j].blue = uchar(color.blue());
 }
 for (int i = 0; i < len; i++)
 for (int j = 0; j < thick; j++) {
 rgb[bih.height-y-i-1][x + len - i - j].red = uchar(color.red());
 rgb[bih.height-y-i-1][x + len - i - j].green = uchar(color.green());
 rgb[bih.height-y-i-1][x + len - i - j].blue = uchar(color.blue());
 rgb[bih.height-y-i-1][x + len - i + j].red = uchar(color.red());
 rgb[bih.height-y-i-1][x + len - i + j].green = uchar(color.green());
 rgb[bih.height-y-i-1][x + len - i + j].blue = uchar(color.blue());
 rgb[bih.height-y-len+i-1][x + len - i - j].red = uchar(color.red());
 rgb[bih.height-y-len+i-1][x + len - i - j].green = uchar(color.green());
 rgb[bih.height-y-len+i-1][x + len - i - j].blue = uchar(color.blue());
 rgb[bih.height-y-len+i-1][x + len - i + j].red = uchar(color.red());
 rgb[bih.height-y-len+i-1][x + len - i + j].green = uchar(color.green());
15
 rgb[bih.height-y-len+i-1][x + len - i + j].blue = uchar(color.blue());
 }
 return 0;
}
3.6 Функция поворота части изображения rotate()
int Image::rotate(int x, int y, int len, bool rotate90, bool rotate180);
Функция принимает координаты прямоугольной области и флаги rotate90 и
rotate180, которые определяют на какой угол поворачивать части в области.
int Image::rotate(int x, int y, int len, bool rotate90, bool rotate180) {
 if (rotate90){
 for (int m=0; m<3; m++)
 for (int i = 0; i<len; i++)
 for (int j = i; j<len-i; j++){
 RGB tmp = rgb[bih.height-y-i][x + j];
 rgb[bih.height-y-i][x + j] = rgb[bih.height-y-j][x + len - i];
 rgb[bih.height-y-j][x + len - i] = rgb[bih.height-y-len+i][x + len - j];
 rgb[bih.height-y-len+i][x + len - j] = rgb[bih.height-y-len+j][x + i];
 rgb[bih.height-y-len+j][x + i] = tmp;
 }
 }
 else if (rotate180){
 for (int m=0; m<2; m++)
 for (int i = 0; i<len; i++)
 for (int j = i; j<len-i; j++){
 RGB tmp = rgb[bih.height-y-i][x + j];
 rgb[bih.height-y-i][x + j] = rgb[bih.height-y-j][x + len - i];
 rgb[bih.height-y-j][x + len - i] = rgb[bih.height-y-len+i][x + len - j];
 rgb[bih.height-y-len+i][x + len - j] = rgb[bih.height-y-len+j][x + i];
 rgb[bih.height-y-len+j][x + i] = tmp;
 }
 }
 else {
 for (int i = 0; i<len; i++)
 for (int j = i; j<len-i; j++){
 RGB tmp = rgb[bih.height-y-i][x + j];
 rgb[bih.height-y-i][x + j] = rgb[bih.height-y-j][x + len - i];
 rgb[bih.height-y-j][x + len - i] = rgb[bih.height-y-len+i][x + len - j];
 rgb[bih.height-y-len+i][x + len - j] = rgb[bih.height-y-len+j][x + i];
16
 rgb[bih.height-y-len+j][x + i] = tmp;
 }
 }
 return 0;
}
Функции класса MyGraphicView
4.1 Конструктор класса MyGraphicView()
MyGraphicView::MyGraphicView(QWidget* parent):QGraphicsView (parent);
В конструкторе класса MainWindoe устанавливается положение сцены в верхний
левый угол и инициализируется группа group класса QGraphicsItemGroup.
MyGraphicView::MyGraphicView(QWidget* parent):QGraphicsView (parent)
{
this->setAlignment(Qt::AlignLeft | Qt::AlignTop);
group = new QGraphicsItemGroup();
}
4.2 Слот нажатия на кнопку мыши
mousePressEvent(QMouseEvent* event)
void MyGraphicView::mousePressEvent(QMouseEvent* event);
В слоте устанавливаются координаты мыши относительно начала сцены,
получаются координаты мыши при ее нажатии и записываются в структуру
coord. Переменной mouse_press присваивается значение true.
void MyGraphicView::mousePressEvent(QMouseEvent* event) {
QPoint pos = mapToScene(event->pos()).toPoint();
coord.x = pos.x();
coord.y = pos.y();
mouse_press = true;
}
4.3 Слот прекращения нажатия кнопки мыши
mouseReleaseEvent(QMouseEvent* event)
void MyGraphicView::mouseReleaseEvent(QMouseEvent* event);
17
В слоте устанавливаются координаты мыши относительно начала сцены,
получаются координаты мыши при ее прекращении нажатия и записываются в
структуру c_end. Переменной mouse_pressed присваивается значение false. Со
сцены удаляются все группы deleteItemsFromGroup() и испускается сигнал
selection().
void MyGraphicView::mouseReleaseEvent(QMouseEvent* event)
{
 if (mouse_press && button_pressed != SQUARE) {
 QPoint pos = mapToScene(event->pos()).toPoint();
 c_end.x = pos.x();
 c_end.y = pos.y();
 if (c_end.x < 0)
 c_end.x = 0;
 if (c_end.y < 0)
 c_end.y = 0;
 }
 mouse_press = false;
 this->deleteItemsFromGroup(group);
 button_pressed = 0;
 emit selection();
}
4.4 Слот движения мыши mouseMoveEvent(QMouseEvent *event)
void MyGraphicView::mouseMoveEvent(QMouseEvent *event);
В слоте устанавливаются координаты мыши относительно начала сцены. Если
была нажата кнопка отрисовки квадрата, то получаются координаты мыши при
ее перемещении относительно нажатия кнопки, удаляются все группы
элементов. Создается новая группа с набором параллельных отрезков и
добавляется на сцену.
void MyGraphicView::mouseMoveEvent(QMouseEvent *event) {
 QPoint pos = mapToScene(event->pos()).toPoint();
 int x = pos.x();
 int y = pos.y();
 this->deleteItemsFromGroup(group);
 group = new QGraphicsItemGroup();
 QPen penBlack(Qt::black);
 if (mouse_press && button_pressed == CIRCLE) {
18
 group->addToGroup(scene->addEllipse(coord.x, coord.y, abs(x-coord.x), abs(x-coord.x),
penBlack));
 scene->addItem(group);
 }
 else if (mouse_press && button_pressed == SQUARE) {
 if (x < 0)
 x = 0;
 y = ((y >= coord.y) ? coord.y + abs(x - coord.x) : coord.y - abs(x - coord.x));
 if (y < 0) {
 y = 0;
 }
 if (y == 0) {
 x = (x >= coord.x) ? coord.x + coord.y : coord.x - coord.y;
 }
 group->addToGroup(scene->addRect(coord.x, coord.y, x-coord.x, y-coord.y, penBlack));
 group->addToGroup(scene->addLine(coord.x, y, x, coord.y, penBlack));
 group->addToGroup(scene->addLine(x, y, coord.x, coord.y, penBlack));
 scene->addItem(group);
 c_end.x = x;
 c_end.y = y;
 }
 else if (mouse_press && button_pressed == ROTATE){
 if (x < 0)
 x = 0;
 y = ((y >= coord.y) ? coord.y + abs(x - coord.x) : coord.y - abs(x - coord.x));
 if (y < 0) {
 y = 0;
 }
 if (y == 0) {
 x = (x >= coord.x) ? coord.x + coord.y : coord.x - coord.y;
 }
 group->addToGroup(scene->addRect(coord.x, coord.y, x-coord.x, y-coord.y, penBlack));
 scene->addItem(group);
 c_end.x = x;
 c_end.y = y;
 }
}
}
4.5 Функция обновления сцены update(QPixmap pixmap)
void MyGraphicView::update(QPixmap pixmap);
19
Функция принимает пиксельную карту изображения, пиксельная карта
добавляется к сцене функцией addPixmap() и загружается на виджет.
void MyGraphicView::update(QPixmap pixmap){
scene = new QGraphicsScene();
scene->addPixmap(pixmap);
this->setScene(scene);
}
4.6 Функция удаления элементов из группы
deleteItemsFromGroup(QGraphicsItemGroup *group)
void MyGraphicView::deleteItemsFromGroup(QGraphicsItemGroup *group);
Функция принимает указатель на группу, перебирает элементы группы
оператором foreach и удаляет их.
void MyGraphicView::deleteItemsFromGroup(QGraphicsItemGroup *group)
{ foreach(QGraphicsItem *item, scene->items())
if(item->group() == group)
delete item;
}
Функции класса Info
5.1 Функция вывода информации об изображении setInfo()
void Info::setInfo();
Функция загружает в виджет подробную информарцию об изображении, размер
изображения, его название, полный путь, размер, версию bmp, а также права на
чтение и запись, хранящуюся в структуре info.
void Info::setInfo() {
ui->_name->setText(info.name);
ui->_path->setText(info.path);
ui->_version->setText(QString::number(info.version)); ui->_size-
>setText(QString::number(info.size) + "Ошибка", "Перед использованием функций откройте байт"Ошибка", "Перед использованием функций откройте ); ui->_width-
>setText(QString::number(info.width) + "Ошибка", "Перед использованием функций откройте пикселей"Ошибка", "Перед использованием функций откройте ); ui->_height-
>setText(QString::number(info.height) + "Ошибка", "Перед использованием функций откройте пикселей"Ошибка", "Перед использованием функций откройте ); ui-
>_readable->setText(info.isReadable ? "Ошибка", "Перед использованием функций откройте Есть"Ошибка", "Перед использованием функций откройте : "Ошибка", "Перед использованием функций откройте Нет"Ошибка", "Перед использованием функций откройте ); ui-
>_writable->setText(info.isWriteable ? "Ошибка", "Перед использованием функций откройте Есть"Ошибка", "Перед использованием функций откройте : "Ошибка", "Перед использованием функций откройте Нет"Ошибка", "Перед использованием функций откройте );
}
20
Функции класса RGB_comp
6.1 Функция обработки слота нажатия на кнопку «ок»
on_ok_clicked()
void RGB_window::on_ok_clicked()
Функция устанавливает публичную перемнную класса _close в 0, для
того, чтобы при закрытии окна rgb_window, не сработала функция.
void RGB_window::on_ok_clicked()
{
this->close();
_close = 0;
}
6.2 Функция получения компонента требуемого для изменения
comp()
int RGB_window::comp();
Функция возвращает значения 1, 2 или 3, для нажатых кнопка R, G
или B соответственно.
int RGB_window::comp() {
if (ui->comp_r->isChecked()) {
return 1; /* red */
}
if (ui->comp_g->isChecked()) {
return 2; /* green */
}
return 3; /* blue */
}
6.3 Функции получения значения get_value()
int RGB_window::get_value();
Функция возвращает 0 или 255, для нажатых кнопок «0» или
«255» соответственно.
int RGB_window::get_value() {
if (ui->min->isChecked())
return ui->min->text().toInt(); /* return zero */
return ui->max->text().toInt(); /* return 255 */
}
21
Тестирование программы.
Запуск программы:
Загрузка изображения:
22
rgb-компонент:
Отрисовка квадрата с диагоналями:
23
Отрисовка окружности:
Поворот части изображения:
24
Заключение
В ходе выполнения работы было создано desktop-приложение с GUI
для обработки файлов-изображений в формате bmp. Для работы
программы были созданы и описаны все необходимые классы и
структуры. Программа была протестирована, результат работы
программы соответствует заданным условиям.
25
Список использованных источников
1. 2. https://ru.wikipedia.org/wiki/BMP
3. http://math.ivanovo.ac.ru/dalgebra/Khashin/gr/bmp/bmp.html
4. https://prog-cpp.ru/
5. https://doc.qt.io/