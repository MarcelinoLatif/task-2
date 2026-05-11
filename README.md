// task 2
using System;
using System.Collections.Generic;

namespace task_2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            List<int> l1 = new List<int>();

            while (true)
            {
                Console.WriteLine("p - Print numbers");
                Console.WriteLine("a - Add a number");
                Console.WriteLine("m - Display mean of the numbers: ");
                Console.WriteLine("s - Display smallest number: ");
                Console.WriteLine("l - Display largest number: ");
                Console.WriteLine("q - Quit");
                Console.WriteLine("Enter your choice pls: ");


                char menue = Convert.ToChar(Console.ReadLine());

                switch (menue)
                {
                    case 'p':
                        if (l1.Count == 0)
                        {
                            Console.WriteLine("[] - the list is empty !!!");
                        }
                        else
                        {
                            Console.WriteLine("[ ");
                            for (int i = 0; i < l1.Count; i++)
                            {
                                Console.Write(l1[i] + " ");
                            }
                            Console.WriteLine("]");
                        }
                    break;

                    case 'a':
                        Console.Write("Enter number: ");
                        int x = Convert.ToInt32(Console.ReadLine());

                        bool found = false;

                        for (int i = 0; i < l1.Count; i++)
                        {
                            if (l1[i] == x)
                            {
                                found = true;
                                break;
                            }
                        }

                        if (found)
                        {
                            Console.WriteLine("Number already exists");
                        }
                        else
                        {
                            l1.Add(x);
                            Console.WriteLine($"{x} added");
                        }
                    break;

                    case 'm':
                        if (l1.Count == 0)
                        {
                            Console.WriteLine("Unable to calculate mean - no data !!!!!");
                        }
                        else
                        {
                            int sum = 0;

                            for (int i = 0; i < l1.Count; i++)
                            {
                                sum += l1[i];
                            }

                            double mean = (double)sum / l1.Count;

                            Console.WriteLine($"The mean is: {mean}");
                        }
                    break;
                    case 's':
                        
                            if (l1.Count == 0)
                            {
                                Console.WriteLine("Unable to calculate smallest num - no data !!!!!");
                            }
                            else
                            {
                               int min = l1[0];

                               for (int i = 1; i < l1.Count; i++)
                               {
                                 if (l1[i] < min)
                                 {
                                    min = l1[i];
                                 }
                               }

                            Console.WriteLine($"Smallest number is: {min}");

                            }
                    break;

                    case 'l':

                        if (l1.Count == 0)
                        {
                            Console.WriteLine("Unable to calculate largest num - no data !!!!!");
                        }
                        else
                        {
                            int max = l1[0];

                            for (int i = 1; i < l1.Count; i++)
                            {
                                if (l1[i] > max)
                                {
                                    max = l1[i];
                                }
                            }

                            Console.WriteLine($"largest number is: {max}");

                        }
                        break;

                    case 'q':
                        Console.WriteLine("Goodbye!");
                    return;

                    default:
                        Console.WriteLine("Invalid choice");
                    break;
                }
            }
        }
    }
}
