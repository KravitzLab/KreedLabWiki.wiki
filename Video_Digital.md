Below is code on how to create video clips based on a visual stimulus. In this example, a tumble feeder is flashing a blue LED when a mouse touches the feed bars. This code will take a larger video file and create clips around these blue flashes. This code can be adapted to create clips based on other inputs, such as a BNC pulse or movement within a region of interest.

# === ROI Setup ===
import cv2

# === CONFIGURATION ===
video_path = "C:/Users/barrett.m/Desktop/event_clips/0424.mp4"
output_image_path = "C:/Users/barrett.m/Desktop/event_clips/roi_preview.jpg"
sample_time_sec = 10 # change to the timestamp you want to sample from

# Example ROI — edit this to test new ones
roi = (800, 100, 50, 50)  # (x, y, w, h)

# === Load video and seek to frame ===
cap = cv2.VideoCapture(video_path)
fps = cap.get(cv2.CAP_PROP_FPS)
frame_number = int(fps * sample_time_sec)
cap.set(cv2.CAP_PROP_POS_FRAMES, frame_number)

ret, frame = cap.read()
if not ret:
    print("❌ Could not read frame.")
else:
    # Draw red rectangle on ROI
    x, y, w, h = roi
    cv2.rectangle(frame, (x, y), (x + w, y + h), (0, 0, 255), 2)
    
    # Save to disk
    cv2.imwrite(output_image_path, frame)
    print(f"✅ ROI preview saved at: {output_image_path}")

cap.release()