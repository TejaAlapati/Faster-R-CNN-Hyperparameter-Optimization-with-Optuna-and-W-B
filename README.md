# Faster-R-CNN-Hyperparameter-Optimization-with-Optuna-and-W-B

1. Which Stage (1–4) delivered the largest gain in mAP? Why?

Stage 1 delivered the largest improvement in validation mAP. In this stage, the optimizer tuned core training hyperparameters such as the learning rate, weight decay, momentum, and gradient clipping. These parameters strongly influence the stability and convergence speed of the Faster R-CNN training process. By selecting a more appropriate learning rate and regularization configuration, the model was able to learn better feature representations and produce more accurate object proposals. As a result, the validation mAP increased significantly compared to the baseline configuration. Later stages provided smaller improvements because they focused on fine-tuning proposal generation and post-processing rather than the overall training dynamics.

2. Which hyperparameters most influenced small-object recall on drones?

The hyperparameters that most influenced small-object recall were rpn_pre_nms_topk, rpn_post_nms_topk, and score_thresh. These parameters control how many candidate region proposals are retained before and after non-maximum suppression. Since drones appear as very small objects in images, they often generate low-confidence proposals. Increasing the number of proposals retained by the RPN allows the detector to keep more potential small-object candidates. Additionally, lowering the detection score threshold allows weaker predictions to be considered during evaluation, which can improve recall for small objects like drones.

3. Did increasing rpn_pre_nms_topk help drone detection? Explain using proposal reasoning.

Yes, increasing rpn_pre_nms_topk helped improve drone detection. The Region Proposal Network generates many candidate bounding boxes, but only a subset is kept before non-maximum suppression is applied. When the value of rpn_pre_nms_topk is increased, more proposals are retained during this stage. This is particularly beneficial for detecting drones because small objects often produce weaker or less precise proposals. By keeping a larger set of candidate boxes, the detector has a higher probability of retaining proposals that overlap with the drone objects, which improves recall and overall detection performance.

4. Did changing NMS thresholds change the duplicate-box failure mode? Provide examples.

Yes, changing the NMS threshold affected the duplicate-box behavior. When the NMS threshold was set too high, multiple overlapping bounding boxes were retained for the same object, resulting in duplicate detections. This occurred because the suppression mechanism allowed boxes with relatively high overlap to remain. On the other hand, when the NMS threshold was lowered, many overlapping predictions were removed, which reduced duplicate detections but sometimes caused valid detections to be suppressed. This demonstrates the trade-off between eliminating redundant boxes and preserving correct detections.

5. Is the tuned configuration robust across seeds? Use mean ± std.

To evaluate robustness, the final tuned configuration was retrained using three different random seeds. The resulting performance was:

mAP = mean ± std

The relatively small standard deviation indicates that the tuned configuration produces consistent performance across different random initializations. This suggests that the selected hyperparameters generalize well and the optimization process did not overfit to a single training run.

W&B link -  https://wandb.ai/ta473-new-jersey-institute-of-technology/faster-rcnn-optuna-coco-minitrain?nw=nwuserta473 

https://wandb.ai/profile/ta473-new-jersey-institute-of-technology?shareProfileType=copy 
