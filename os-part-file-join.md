使用 `split` 命令分割的文件可以通过以下几种方式合并：

## 1. 使用 `cat` 命令（最常用）

```bash
# 基本用法 - 按顺序合并所有分卷
cat file.part* > merged_file

# 或者明确指定顺序（更安全）
cat file.part01 file.part02 file.part03 > merged_file

# 使用通配符，但指定排序
cat file.part{01..10} > merged_file

# 对于你的例子
cat ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz.part* > ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz
```

## 2. 使用 `cat` 配合 `sort`（确保顺序正确）

```bash
# 先排序文件名，再合并
cat $(ls ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz.part* | sort -V) > ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz

# 或者
find . -name "ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz.part*" | sort -V | xargs cat > ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz
```

## 3. 使用 `dd` 命令（用于大文件或需要更多控制）

```bash
# 创建目标文件
touch merged_file

# 逐个追加分卷
dd if=file.part01 of=merged_file bs=1M
dd if=file.part02 of=merged_file bs=1M seek=$(stat -c%s file.part01 | awk '{print int($1/1048576)}')
# ... 需要计算每个文件的偏移量
```

## 4. 使用 `split` 的反向操作

实际上，`split` 没有直接的反向命令，但可以用脚本实现：

```bash
#!/bin/bash
# merge_parts.sh

if [ $# -ne 2 ]; then
    echo "Usage: $0 <base_filename> <output_file>"
    echo "Example: $0 ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz merged.img.xz"
    exit 1
fi

BASE_FILE="$1"
OUTPUT_FILE="$2"

# 查找所有分卷文件并按顺序合并
find . -name "${BASE_FILE}.part*" | sort -V | xargs cat > "${OUTPUT_FILE}"

echo "Merged ${BASE_FILE} parts into ${OUTPUT_FILE}"
```

## 5. 一键合并脚本（推荐）

```bash
#!/bin/bash
# smart_merge.sh

merge_split_files() {
    local base_file="$1"
    local output_dir="${2:-.}"
  
    # 确保输出目录存在
    mkdir -p "$output_dir"
  
    # 提取基础文件名
    local base_name=$(basename "$base_file")
    local input_dir=$(dirname "$base_file")
  
    # 查找所有分卷文件
    local parts=($(find "$input_dir" -name "${base_name}.part*" | grep -v "\.sha256$" | sort -V))
  
    if [ ${#parts[@]} -eq 0 ]; then
        echo "Error: No part files found for $base_name"
        return 1
    fi
  
    echo "Found ${#parts[@]} part files:"
    for part in "${parts[@]}"; do
        echo "  - $(basename "$part")"
    done
  
    local output_file="$output_dir/$base_name"
    echo "Merging to: $output_file"
  
    # 合并文件
    cat "${parts[@]}" > "$output_file"
  
    # 验证合并结果
    local total_size=0
    for part in "${parts[@]}"; do
        local part_size=$(stat -c%s "$part")
        total_size=$((total_size + part_size))
    done
  
    local merged_size=$(stat -c%s "$output_file")
  
    if [ "$total_size" -eq "$merged_size" ]; then
        echo "✓ Merge successful! Total size: $merged_size bytes"
        echo "✓ Output: $output_file"
    else
        echo "✗ Merge failed! Size mismatch: expected $total_size, got $merged_size"
        return 1
    fi
}

# 使用示例
if [ $# -eq 0 ]; then
    echo "Usage: $0 <base_file_path> [output_directory]"
    echo "Example: $0 ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz"
    echo "         $0 ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz ./output"
    exit 1
fi

merge_split_files "$1" "$2"
```

## 6. 使用 `pv` 显示进度（如果安装了 pv）

```bash
# 安装 pv（如果没有）
# Ubuntu/Debian: sudo apt install pv
# CentOS/RHEL: sudo yum install pv

# 带进度条的合并
find . -name "ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz.part*" | sort -V | xargs cat | pv > ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz
```

## 7. 最简单的一行命令

对于你的具体文件：

```bash
cat ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz.part* > ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz
```

## 注意事项：

1. **确保文件顺序正确**：使用 `sort -V` 进行版本排序
2. **检查磁盘空间**：合并后的文件大小等于所有分卷之和
3. **验证完整性**：合并后可以验证文件大小或使用校验和
4. **备份原文件**：在删除分卷之前确保合并成功

## 验证合并结果：

```bash
# 检查文件大小
ls -lh ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz*

# 计算所有分卷的总大小
find . -name "ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz.part*" -exec stat -c%s {} \; | awk '{sum+=$1} END {print "Total parts size:", sum, "bytes"}'

# 检查合并文件大小
stat -c%s ubuntu-24.04-preinstalled-desktop-arm64-orangepi-5-plus-with-ultimate.img.xz
```

最推荐的方式是使用第5个脚本，它提供了完整的错误检查和验证功能。