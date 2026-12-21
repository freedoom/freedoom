all: freedm.6 freedoom1.6 freedoom2.6 io.github.freedoom.FreeDM.png \
     io.github.freedoom.Phase1.png io.github.freedoom.Phase2.png

freedm.6: freedoom.6
	sed -e s/freedoom/freedm/ $< > $@

freedoom1.6: freedoom.6
	sed -e s/freedoom/freedoom1/ $< > $@

freedoom2.6: freedoom.6
	sed -e s/freedoom/freedoom2/ $< > $@

io.github.freedoom.FreeDM.png: ../graphics/titlepic/freedm_title2.png
	./pillow-resize $< $@ 64 64

io.github.freedoom.Phase1.png: ../sprites/playa2a8.png
	./pillow-compose $< $@ 64 64

io.github.freedoom.Phase2.png: ../sprites/heada1.png
	./pillow-compose $< $@ 64 64

clean:
	$(RM) freedm.6 freedoom1.6 freedoom2.6 *.png
