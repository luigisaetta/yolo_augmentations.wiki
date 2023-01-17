The following function, contained in common_functions.py, can be used to visualize an image with all the BB, for example for testing purposes:

`# Visualize the image with all the BB on top`
`def show_image_and_bbs(img, list_bb):`
    `# img is jpg and list_bb in yolo format`
    `n_boxes = len(list_bb)`
    `dh, dw, _ = img.shape`
    `new_image = img.copy()`
    
    `# iterate over all bb`
    `for i, bb in enumerate(list_bb):`
        `l, r, t, b = yolo_to_cv2(bb, dh, dw)`

        `# we show only the global BB in red to avoid messing the image`
        `if i == n_boxes - 1:`
            `color = (255, 0, 0)  # red`
            `tickness = 2`
        `else:`
            `color = (0, 255, 0)`
            `tickness = 1`

        `new_image = cv2.rectangle(new_image, (l, t), (r, b), color, tickness)`

    `plt.imshow(new_image);`