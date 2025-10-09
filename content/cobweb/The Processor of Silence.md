using System;
using System.Threading.Tasks;

class ProcessorOfSilence
{
    static void SimulateWork()
    {
        for (int i = 0; i < 100; i++)
        {
            double x = Math.Pow(i, 2) - Math.Pow(i, 2);
        }
    }

    static async Task WaitForNothing()
    {
        for (int i = 0; i < 3; i++)
        {
            await Task.Delay(10);
            SimulateWork();
        }
    }

    static void Main()
    {
        WaitForNothing().Wait();
        // The silence is the result.
    }
}
