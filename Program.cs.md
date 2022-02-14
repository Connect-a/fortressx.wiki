- [win-x64](files/hoge-win64.exe)  
- [win-x86](files/hoge-win86.exe)  

destってフォルダにエクスポートされる。先頭がUnityFSって読めた場合、変換しない。  
ex)  
>./hoge.exe ./target "hogehoge" 8 y  

>./hoge.exe <フォルダを指定> "<キーを指定>" <カットサイズを指定> <y と入力した場合、プレーンなAssetをコピー>  

```cs
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Security.Cryptography;
using System.Text;

namespace hoge
{
  class Program
  {
    static void Main(string[] args)
    {
      if (args.Length < 3) return;
      var src = new DirectoryInfo(args[0]);
      if (!src.Exists) return;
      var key = args[1];
      var result = int.TryParse(args[2], out var cutSize);
      if (!result) return;
      
      var dest = Directory.CreateDirectory($".\\dest\\{src.FullName.Split("\\").Last()}");
      var shouldCopyPlainAsset = (args.Length >= 4 && args[3] == "y");

      var state = String.Empty;
      foreach (var f in src.EnumerateFiles("*.*", SearchOption.AllDirectories))
      {
        var path = f.FullName.Replace($"{src.FullName}\\", String.Empty);
        var destPath = Path.Combine(dest.FullName, path);

        using var file = f.OpenRead();
        var buf = new byte[7];
        file.Read(buf);
        if (Encoding.ASCII.GetString(buf) == "UnityFS")
        {
          if (shouldCopyPlainAsset)
          {
            Directory.CreateDirectory(Path.GetDirectoryName(destPath) ?? "");
            using var copy = File.Create(destPath);
            file.Position = 0;
            file.CopyTo(copy);
          }
          continue;
        }

        if (state != f.DirectoryName)
        {
          state = f.DirectoryName;
          Console.WriteLine(state);
        }

        var k = Encoding.UTF8.GetBytes($"{key}{file.Length - cutSize}");
        var digest = MD5.Create().ComputeHash(k);

        Directory.CreateDirectory(Path.GetDirectoryName(destPath) ?? "");
        using var o = File.Create(destPath);

        file.Position = cutSize;
        for (int i = 0; i < file.Length; i++)
        {
          int n = file.ReadByte();
          if (n == -1) break;
          o.WriteByte((byte)(n ^ digest[i % digest.Length]));
        }
      }
    }
  }
}
```