[win-x64](files/hoge.exe)  
destってフォルダにエクスポートされる。先頭がUnityFSって読めた場合、変換しない。　　
ex)  
>./hoge.exe ./target "hogehoge" 8  

>./hoge.exe <フォルダを指定> "<キーを指定>" <カットサイズを指定>  

```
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
      if (args.Length != 3) return;

      var dir = new DirectoryInfo(args[0]);
      var key = args[1];
      var result = int.TryParse(args[2], out var cutSize);
      if (!result) return;
      var dest = Directory.CreateDirectory("./dest");
      var state = "";
      foreach (var f in dir.EnumerateFiles("*.*", SearchOption.AllDirectories))
      {
        using var file = f.OpenRead();
        var buf = new byte[7];
        file.Read(buf);
        if (Encoding.ASCII.GetString(buf) == "UnityFS") continue;

        if (state != f.DirectoryName)
        {
          state = f.DirectoryName;
          Console.WriteLine(state);
        }

        file.Position = cutSize;
        var k = Encoding.UTF8.GetBytes(key + (file.Length - cutSize).ToString());
        var digest = MD5.Create().ComputeHash(k);

        var path = f.FullName.Replace($"{dir.FullName}\\", "");
        var destPath = Path.Combine(dest.FullName, path);
        Directory.CreateDirectory(Path.GetDirectoryName(destPath));
        using var o = File.Create(destPath);
        foreach (var b in XORdecrypt(file, digest)) o.WriteByte(b);
      }
    }

    public static IEnumerable<byte> XORdecrypt(FileStream stream, byte[] key)
    {
      for (int i = 0; i < stream.Length; i++)
      {
        int n = stream.ReadByte();
        if (n == -1) yield break;
        yield return (byte)(n ^ key[i % key.Length]);
      }
    }
  }
}
```