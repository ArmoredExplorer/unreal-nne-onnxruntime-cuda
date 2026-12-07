GPU compatibility: what I found so far
I searched Unreal’s forums and other public discussions for reports and explicitly confirm a successful Markerless Motion Capture solve.

I have not found a qualifying report yet. I did find useful evidence about the plugin’s actual inference path:
- An Unreal forum report from November 1, 2026 describes the Markerless body solve crashing on an RTX 4090. Its log explicitly shows onnxruntime.dll, DmlCommandRecorder.cpp, and a DirectML device error. Another user reports the same issue on an RTX 4070 laptop. That confirms ONNX Runtime + DirectML are involved in the Markerless workflow, but it does not establish which model format or runtime interface the body-tracker plugin exposes. 
  
  Epic Developer Community Forums
- A separate UE 5.8.2 report describes a Markerless Stage 4 GPU reset on an RTX 5070, again showing onnxruntime.dll and DmlExecutionProvider. The same user says the workflow completed on an RTX 5090 system. This is evidence that the DirectML path is used, but also that a newer GPU does not guarantee a trouble-free solve. 
  
  Epic Developer Community Forums
So far, the absence of a GTX success report is not proof that those cards fail. It means I cannot responsibly call either card confirmed compatible.
More GPU reports: the useful comparisons
I found a few successful tests on newer NVIDIA cards. None is a confirmed GTX  test:
GPU and system	Reported result
RTX 3060 12GB, i5-10400F, 32GB RAM	A user demonstrated a successful UE 5.9 Preview 2 Markerless solve. The body solve took about 35 minutes in their comparison video.  YouTube
RTX 3090 24GB, Ryzen 9 5900X, 64GB RAM	A UE 5.8 user completed a 300-frame, body-plus-face test. Their processing times ranged from 5m37s to 9m41s, depending on preview settings.  Epic Developer Community Forums
RTX 5070 Ti, 32GB RAM	A detailed October 2026 test reports successful solves of four clips, each around 12–14 seconds, on UE 5.8.4. The author measured roughly 18–19GB of committed memory for clips of 240–280 frames.  GitHub+1
GTX 1660 Super	One Reddit user says their PC with an i5-11400F and 1660 Super “doesn't support” it. They provide no error log or explanation, so this is only a weak negative report.  reddit.com

Epic's published recommendation for MetaHuman Animator is an RTX 3070 or equivalent, with 8GB VRAM. That is a recommendation, not a published minimum that proves older cards cannot work. 

Epic Developer Community

My buying assessment: I still cannot recommend buying a GTX specifically for Markerless as a known-working solution. Both have 8GB, but neither has a confirmed success report that I could locate. The GTX 1660 Super report adds some caution, although it does not prove the Pascal cards will fail. An inexpensive inference with a return option would be a reasonable experiment; I would not spend a large part of your budget on one without being able to test it.
What I discovered about the plugin's internal models
I found a particularly useful October 2026 forum post from someone who had examined the installed plugin package while asking Epic about its runtime models and licensing.

They identify two runtime modules:
- BodyTracker
- Segmentation
They also list several model and asset groups inside the plugin:
Package contents identified by the user	Named technology or asset
Models/Offline/camera_calib	GeoCalib
Detectron2/*	Detectron2
Models/Offline/chmr_backbone, chmr_head	CHMR
Models/Offline/hue_step_simplified, hue_finalStep_simplified	HUE
SKM_SMPL, IK_SMPL, RTG_SMPL_MH	SMPL-related assets

The same post mentions license notices for Detectron2, SAM2, DINOv2, GeoCalib and ViTPose. 

Epic Developer Community Forums+1

This is important: the Markerless plugin is not just one neural-network model. It appears to be a pipeline containing several model families and additional body-fitting assets. Replacing one inference backend may accelerate some stages without replacing the entire pipeline.
Is ONNX Runtime actually used by the body solver?
I found stronger evidence than we had before.

A user who tested the Markerless plugin on an RX 6800 XT reported that the body solve crashed with:

NNERuntimeORTDml

They disabled the DirectML library, which caused the body processing to fall back to CPU. They then specifically reported a memory allocation problem during the ViTPose 2D keypoint stage. Their body solve eventually completed using CPU processing and a large Windows page file. 

note.com+1

That is meaningful evidence that ONNX Runtime with DirectML is involved in at least part of the Markerless body-processing pipeline. It makes an ORT CUDA backend a much more concrete possibility than it was before.

There is still one important unknown: we don't yet know whether every model stage uses ORT, whether all model assets are represented as ONNX internally, or whether BodyTracker allows its inference backend to be replaced through the same NNE interface used by the face tracker.

A model loaded by ONNX Runtime does not necessarily have to exist as a separate .onnx file on disk; it could be packaged into an Unreal asset or another serialized container. We need the actual package to establish that.
The binary download and scan
Package not obtained
I opened the official Fab plugin listing. It is free, but the listing presents an Add to My Library action rather than an anonymous downloadable ZIP. The installation route is through Fab or the Epic Launcher. 

Fab

A user on Epic's forum documented that the plugin can be installed into a project at:
YourProject/
    Plugins/
        Marketplace/
            MetaHumanBodyTracker/


They then copied that plugin folder into the UE 5.8 engine's MetaHuman plugin directory. 

Epic Developer Community Forums

I could not retrieve the actual package from the public listing, so I have not scanned its DLLs, Unreal assets, or model files. I don't want to pretend I have inspected binaries that I haven't obtained.
What I would inspect once we have the package
The most useful material is the MetaHumanBodyTracker plugin folder. In particular:
File or folder	What we need to establish
MetaHumanBodyTracker.uplugin	Module names, dependencies, loading configuration
Binaries/Win64/	DLL dependencies, imported functions, exported symbols, strings and runtime libraries
Source/ if included	Whether the plugin directly uses NNE, ORT, DirectML or another inference interface
Content/Models/ or equivalent	Model asset types, metadata, input/output tensor shapes and model serialization
Config/	Backend selectors, console variables and hard-coded runtime choices

I would specifically look for onnxruntime.dll, DirectML references, NNE model assets, ORT session creation, and any backend selection code. Then we can establish whether a CUDA provider can be registered as a replacement or whether the body tracker needs an adapter.

The implementation strategy I'd investigate is:
Possible future inference architecture
MetaHuman BodyTracker pipeline


Unreal NNE / ONNX Runtime interface


DirectML

WDDM display GPU


CUDA

Future NVIDIA compute card



Conceptual design only; we still need to verify that BodyTracker exposes a replaceable backend.
One important detail: I would not start writing the CUDA backend blindly. First we should inspect the actual plugin and identify which stages use ORT. That will tell us whether we can reuse the existing CUDA NNE runtime approach, need a Windows port, or need a custom adapter for BodyTracker.

The next useful step is to install the free Fab plugin through UE 5.8 and upload the MetaHumanBodyTracker folder (or a ZIP of it). Then we can do the actual package and binary inspection rather than guessing from forum logs.
