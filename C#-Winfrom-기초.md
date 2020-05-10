## C# Winfrom 기초 
참고 사이트: https://udpark.tistory.com/category/IT%20-%20Language/C%23%20Windows%20Forms?page=2
Windows From 은 .Net 1.0 부터 지원되는 윈도우 기반 데스크탑 어플리케이션을 만들기 위한 프레임워크
프로젝트 생성 
Visual studio -> Visual C# -> Windows Forms 앱 (.NET Framwork)

Form.cs 화면으로 이동하는 방식 
1.	F7 누르기
2.	오른쪽 마우스를 클릭해 코드보기
3.	솔루션 탐색기에서 Form.cs 선택

기본 형식 이해하기

`using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace WindowsFormsApp2
{
    public partial class Form1 : Form
    {

        public Form1()
        {
            /*public Form1 이라는 창 화면을 
              InitializeComponent();함수를 적용해
              디자인한 화면으로적용*/
            InitializeComponent();

            /*button1이 클릭되었을 때 button_Click() 함수 적용 */
            this.button1.Click += new System.EventHandler(this.button1_Click_1);

        }

        /*private (클래스 내에서만 접근 가능 )로 button1_Click 함수 생성*/

            MessageBox.Show("Hello World");
        }
    }
}
`





