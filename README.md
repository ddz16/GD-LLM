## Prepare Dataset

```bash
export REPO_ROOT=/group/40009/dazhaodu/GD-LLM
export SS_ROOT=/apdcephfs_gy2/share_303094921/hunyuan/yujiazhang/dazhaodu/GD-LLM-data
export HF_HOME=/apdcephfs_gy2/share_303094921/hunyuan/yujiazhang/dazhaodu/hf
export HF_TOKEN=your_huggingface_token_here

mkdir -p $SS_ROOT/data/annotations
mkdir -p $SS_ROOT/data/train
mkdir -p $SS_ROOT/data/media
mkdir -p $SS_ROOT/data/vlm3r/annotations/vsibench_train
mkdir -p $SS_ROOT/data/vlm3r/media/scannet
mkdir -p $SS_ROOT/data/vsi_590k/annotations
mkdir -p $SS_ROOT/data/vsi_590k/media

ln -sfn $SS_ROOT/data $REPO_ROOT/data

# Download all jsons
hf download Journey9ni/SpatialStackData \--repo-type dataset \--include "*.json" \--local-dir $SS_ROOT/data/annotations
# Build 4 directory linkage
ln -sfn ../annotations/spar_234k.json \
$SS_ROOT/data/train/spar_234k.json
ln -sfn ../annotations/llava_hound_64k.json \
$SS_ROOT/data/train/llava_hound_64k.json
# Verification
ln -sfn ../../../annotations/merged_qa_scannet_train.json \
$SS_ROOT/data/vlm3r/annotations/vsibench_train/merged_qa_scannet_train.json
ln -sfn ../../annotations/vsi_appearance_order_vsibench_scannet.json \
$SS_ROOT/data/vsi_590k/annotations/vsi_appearance_order_vsibench_scannet.json
ls -l $SS_ROOT/data/train
ls -l $SS_ROOT/data/vlm3r/annotations/vsibench_train
ls -l $SS_ROOT/data/vsi_590k/annotations

# Download SPAR Media Dataset
# First download all .tar.gz files
mkdir -p $SS_ROOT/data/media/spar
hf download jasonzhango/SPAR-7M \--repo-type dataset \--revision 976c19177468eabe64e9e2dd0f0450cd32dacc1f \--include "spar-*.tar.gz" \--local-dir $SS_ROOT/data/media/spar
# Check all splits existence
ls $SS_ROOT/data/media/spar/spar-*.tar.gz | sort
# Do concatenation unzip operation (very long, recommend to use tmux session >1h)
cat spar/spar-00.tar.gz spar/spar-01.tar.gz spar/spar-02.tar.gz spar/spar-03.tar.gz spar/spar-04.tar.gz spar/spar-05.tar.gz spar/spar-06.tar.gz spar/spar-07.tar.gz spar/spar-08.tar.gz spar/spar-09.tar.gz spar/spar-10.tar.gz spar/spar-11.tar.gz spar/spar-12.tar.gz spar/spar-13.tar.gz > spar_full.tar.gz
gzip -d spar_full.tar.gz
tar -xvf spar_full.tar -C .
# Do final check
find $SS_ROOT/data/media/spar -maxdepth 2 -type d | sort | head -n 50

# Download LLaVA-Hound Media Dataset
# First download the train_300k subtree
mkdir -p $SS_ROOT/data/media/llava_hound
hf download ShareGPTVideo/train_video_and_instruction \--repo-type dataset \--include "train_300k/**" \--local-dir $SS_ROOT/data/media/llava_hound
# Check all chunks
find $SS_ROOT/data/media/llava_hound/train_300k -maxdepth 1 -name 'chunk_*.tar.gz' | sort | head
find $SS_ROOT/data/media/llava_hound/train_300k -maxdepth 1 -name 'chunk_*.tar.gz' | wc -l
# Unzip all chunks to frames/
mkdir -p $SS_ROOT/data/media/llava_hound/frames
find $SS_ROOT/data/media/llava_hound/train_300k \-maxdepth 1 -name 'chunk_*.tar.gz' -print0 \
| xargs -0 -P"$(nproc)" -I{} tar -I pigz -x -f "{}" \-C $SS_ROOT/data/media/llava_hound/frames
# Verify the structure
find $SS_ROOT/data/media/llava_hound/frames -maxdepth 2 | head -n 30

# Download VLM-3R Dataset
# Download the dataset. Remember to get access first!!
mkdir -p $SS_ROOT/data/vlm3r/media/scannet
hf download Journey9ni/aweb \--repo-type dataset \--include "ScanNet/videos/train/**" \--local-dir $SS_ROOT/data/vlm3r/media/scannet
# Change the name
mv $SS_ROOT/data/vlm3r/media/scannet/ScanNet/videos/train \
$SS_ROOT/data/vlm3r/media/scannet/videos
# Verify the result
find $SS_ROOT/data/vlm3r/media/scannet -maxdepth 2 -type d | sort | head -n 30
# Make shared entry for VSI-590K
ln -sfn ../../vlm3r/media/scannet/videos \
$SS_ROOT/data/vsi_590k/media/scannet
# Check
ls -l $SS_ROOT/data/vsi_590k/media
readlink -f $SS_ROOT/data/vsi_590k/media/scannet

# Final Review
# Check 4 annotations
ls -l $REPO_ROOT/data/train/spar_234k.json
ls -l $REPO_ROOT/data/train/llava_hound_64k.json
ls -l $REPO_ROOT/data/vlm3r/annotations/vsibench_train/merged_qa_scannet_train.json
ls -l $REPO_ROOT/data/vsi_590k/annotations/vsi_appearance_order_vsibench_scannet.json
# Check 3 media files
ls -ld $REPO_ROOT/data/media
ls -ld $REPO_ROOT/data/media/spar
ls -ld $REPO_ROOT/data/media/llava_hound
ls -ld $REPO_ROOT/data/vlm3r/media
ls -ld $REPO_ROOT/data/vsi_590k/media
# Check soft link paths
readlink -f $REPO_ROOT/data
readlink -f $REPO_ROOT/data/vsi_590k/media/scannet
```
