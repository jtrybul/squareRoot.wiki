using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace FindSquareRoot
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Calculate_Click(object sender, EventArgs e)
        {
            try
            {
                if (double.Parse(textBox1.Text) >= 0)
                {
                    label3.Visible = true;
                    label2.Visible = true;
                    double squareRoot = Math.Sqrt(double.Parse(textBox1.Text));
                    label3.Text = (squareRoot).ToString();
                }

                else if (double.Parse(textBox1.Text) < 0)
                    {
                        label3.Text = "Number cannot be negative";
                        label3.Visible = true;
                        label2.Visible = false;
                    }
                else
                {
                    throw (new ArgumentException("Number can't be negative"));
                }
                
            }
            catch (FormatException a)
            {
                label3.Text = a.Message;
                label3.Visible = true;
                label2.Visible = false;
            }
        }
    }
}
