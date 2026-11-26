# QCAD CLI と既知の注意点

QCAD 3.32.9 Community (macOS) で実機検証済み。

## CLI 起動

```bash
/Applications/QCAD.app/Contents/Resources/qcad \
    -no-gui \
    -no-dock-icon \
    -allow-multiple-instances \
    -autostart /absolute/path/to/script.js
```

| フラグ | 意味 |
|---|---|
| `-no-gui` | GUI を起動しない |
| `-no-dock-icon` | macOS の Dock にアイコンを表示しない |
| `-allow-multiple-instances` | GUI 版 QCAD が起動中でも並行実行できる |
| `-autostart <path>` | 指定した JS スクリプトを実行する |

## 注意点

### 1. JS で例外が発生しても exit 0 になる

QCAD は autostart スクリプト内で例外が発生しても **常に exit 0** を返す。

**対策**: ラッパスクリプト (`qcad-draw.sh`) で、以下を組み合わせて判定する:
- try/catch で `.error` ファイルを書き出す
- stdout に `QCAD_ERROR:` マーカーを出力する
- DXF ファイルの存在とサイズを確認する

### 2. `-platform offscreen` は macOS で使えない

macOS 版の QCAD には Qt の cocoa プラグインのみが同梱されている。`-platform offscreen` を指定すると abort する。

**対策**: `-no-gui -no-dock-icon` だけで headless 実行できる。

### 3. `addObject` のデフォルトは属性を上書きする

`RAddObjectsOperation.addObject(entity)` の第2引数を省略するか `true` にすると、エンティティの属性（レイヤー、色など）がドキュメントのカレント属性で上書きされる。

**対策**: 常に `addObject(entity, false)` を使う。

### 4. `setLayerName()` が機能しない

エンティティに対して `setLayerName("MyLayer")` を呼び出しても DXF に反映されない。

**対策**: `entity.setLayerId(doc.getLayerId("MyLayer"))` を使う。

### 5. SPLINE の fit point は DXF エクスポートで消える

`RSplineData.appendFitPoint()` で作成した SPLINE は、DXF エクスポート時に "Discarding spline: not enough control points given." という警告が出て消える。

**対策**: `appendControlPoint()` を使う。degree=3 の場合は最低 4 つの制御点が必要。

### 6. レイヤーの追加には `RModifyObjectsOperation` を使う

`RAddObjectOperation` や `RAddObjectsOperation` でレイヤーを追加しても反映されない。

**対策**: `RModifyObjectsOperation` にレイヤーオブジェクトを追加し、applyOperation を実行する。

### 7. Community 版は DXF しかエクスポートできない

`di.exportFile()` で BMP/SVG/PNG/PDF を指定しても "No suitable exporter found" で失敗する。

**対策**: DXF → PNG の変換は Python の `ezdxf[draw]==1.4.2` で行う。

### 8. `di.destroy()` は存在しない

`RDocumentInterface` には `destroy()` メソッドが存在しない。呼び出すと TypeError 例外が発生する。

**対策**: 呼び出さず、GC に任せる。

### 9. Plugin loader の libqcadtrace.dylib エラー

起動時に `Cannot load library libqcadprojsapi.dylib` というエラーが出るが、Community 版では正常動作に影響しない。

**対策**: 無視してよい。

## DXF → PNG 変換

```bash
uv run --with 'ezdxf[draw]==1.4.2' python -c "
import ezdxf
from ezdxf.addons.drawing import matplotlib as mpl_draw
doc = ezdxf.readfile('input.dxf')
mpl_draw.qsave(doc.modelspace(), 'output.png', dpi=150)
"
```
