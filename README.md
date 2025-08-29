2 - using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using static System.Console;

namespace ConsoleApp1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            int idade = 75;   
            if (idade >= 0 && idade <= 12)
            {
                WriteLine($"Sua idade é de {idade}, você é Criança!");
            }
            else if (idade>= 13 && idade <= 17)
            {
                WriteLine($"Sua idade é de {idade}, você é Adolescente!");
            }
            else if (idade >= 18 && idade <= 59)
            {
                WriteLine($"Sua idade é de {idade}, você é Adulto!");
            }
            else
            {
                WriteLine($"Sua idade é de {idade}, você é Idoso!");
            }
            ReadKey();
        }
    }
}
