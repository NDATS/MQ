<script>
import { create, all } from "mathjs";
const math = create(all);
import questions from "./questions.json";
import answers from "./answers.json";
import mqImage from "@/assets/mq.png";

export default {
	data() {
		return {
			lang: "en",
			questions: questions,
			answers: answers,
			scorebox: false,
			errorbox: false,
			score: 0,
			avg: 0,
			scoreQuote: "",
			progress: 0,
			point1: { x: 251, y: 337 },
			point5: { x: 1352, y: 337 },
			arrowColor: "#663399",
		};
	},
	created() {
		this.shuffleQuestions();
	},
	methods: {
		shuffleQuestions() {
			this.questions = this.questions.sort(() => Math.random() - 0.5);
		},
		checkscore() {
			this.errorbox = false;
			const l = this.questions.length;

			for (let i = 0; i < l; i++) {
				this.questions[i].unanswered = this.questions[i].val === null;
			}

			for (let i = 0; i < l; i++) {
				if (this.questions[i].val === null) {
					this.errorbox = true;
					this.scoreQuote =
						"You must answer all questions before submitting. Even if a question does not apply, please select N/A.";
					return;
				}
			}

			this.scorebox = true;
			let num_questions = l;
			let score = 0;

			for (let i = 0; i < l; i++) {
				const x = parseInt(this.questions[i].val, 10);
				if (x === 0) {
					num_questions -= 1;
				}
				score += x;
			}

			this.score = score;
			this.avg = (score / num_questions).toFixed(2);

			const autism_mean = 4.15;
			const autism_sd = 0.347;
			const autismpercentile = math.ceil(
				(100 *
					(1 -
						math.erf(
							(autism_mean - this.avg) / (math.sqrt(2) * autism_sd)
						))) /
					2
			);

			const allistic_mean = 3.19;
			const allistic_sd = 0.578;
			const allisticpercentile = math.ceil(
				(100 *
					(1 -
						math.erf(
							(allistic_mean - this.avg) / (math.sqrt(2) * allistic_sd)
						))) /
					2
			);

			this.scoreQuote =
				"This score suggests that you are more monotropic than about " +
				autismpercentile +
				"% of Autistic people and about " +
				allisticpercentile +
				"% of allistic people based on data from the initial validation study.";

			setTimeout(() => {
				this.drawArrow();
			}, 100);
		},
		updateProgress() {
			this.progress = this.completedQuestions;
		},
		calculateScorePosition(point1, point5) {
			const scoreRatio = (this.avg - 1) / 4;
			return {
				x: point1.x + scoreRatio * (point5.x - point1.x),
				y: point1.y + scoreRatio * (point5.y - point1.y),
			};
		},
		drawArrow() {
			const image = this.$refs.image;
			const arrow = this.$refs.arrow;
			const arrowdot = this.$refs.arrowdot;
			if (!image || !arrow || !arrowdot) return;

			const { scaleX, scaleY } = this.getScaleFactors(image);

			const scaledPoint1 = {
				x: this.point1.x * scaleX,
				y: this.point1.y * scaleY,
			};
			const scaledPoint5 = {
				x: this.point5.x * scaleX,
				y: this.point5.y * scaleY,
			};

			const scorePosition = this.calculateScorePosition(
				scaledPoint1,
				scaledPoint5
			);
			arrow.style.left = `${scorePosition.x}px`;
			arrow.style.top = `${scorePosition.y}px`;
			arrowdot.style.left = `${scorePosition.x}px`;
			arrowdot.style.top = `${scorePosition.y}px`;

			const unscaledScorePosition = this.calculateScorePosition(
				this.point1,
				this.point5
			);
			this.drawImageWithDot(unscaledScorePosition);
		},
		getScaleFactors(image) {
			return {
				scaleX: image.clientWidth / image.naturalWidth,
				scaleY: image.clientHeight / image.naturalHeight,
			};
		},
		drawImageWithDot(scorePosition) {
			const canvas = this.$refs.canvas;
			const ctx = canvas.getContext("2d");
			const img = new Image();
			img.src = mqImage;

			img.onload = () => {
				canvas.width = img.width;
				canvas.height = img.height;
				ctx.drawImage(img, 0, 0);

				const dotX = scorePosition.x;
				const dotY = scorePosition.y;

				ctx.beginPath();
				ctx.arc(dotX, dotY, 8, 0, Math.PI * 2, true);
				ctx.fillStyle = this.arrowColor;
				ctx.fill();

				this.drawArrowOnCanvas(ctx, dotX, dotY);
			};
		},
		drawArrowOnCanvas(ctx, x, y) {
			const arrowHeight = 40;
			const arrowWidth = 20;
			const lineWidth = 8;

			ctx.beginPath();
			ctx.moveTo(x, y);
			ctx.lineTo(x, y - arrowHeight);
			ctx.strokeStyle = this.arrowColor;
			ctx.lineWidth = lineWidth;
			ctx.stroke();

			ctx.beginPath();
			ctx.moveTo(x - arrowWidth / 2, y - arrowHeight);
			ctx.lineTo(x + arrowWidth / 2, y - arrowHeight);
			ctx.lineTo(x, y - arrowHeight - arrowWidth);
			ctx.closePath();
			ctx.fillStyle = this.arrowColor;
			ctx.fill();

			ctx.beginPath();
			ctx.arc(x, y - arrowHeight - 40, 8, 0, Math.PI * 2, true);
			ctx.fillStyle = this.arrowColor;
			ctx.fill();
		},
	},
	computed: {
		completedQuestions() {
			return this.questions.filter((item) => item.val !== null).length;
		},
		progressWidth() {
			return `${(this.progress / this.questions.length) * 100}%`;
		},
	},
	mounted() {
		window.addEventListener("resize", this.drawArrow);
	},
	beforeUnmount() {
		window.removeEventListener("resize", this.drawArrow);
	},
};
</script>

<template>
	<div class="questions">
		<div
			v-for="(item, index) in questions"
			:key="index"
			:class="{ unanswered: item.unanswered }"
		>
			<div class="question">
				{{ item.question[lang] }}
			</div>
			<div v-if="!item.reverse" class="selections hasColor">
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '0'" v-model="item.val" value="0" @change="updateProgress" />
					<label :for="'r' + index + '0'">{{ answers.na[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '1'" v-model="item.val" value="1" @change="updateProgress" />
					<label :for="'r' + index + '1'">{{ answers.sd[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '2'" v-model="item.val" value="2" @change="updateProgress" />
					<label :for="'r' + index + '2'">{{ answers.d[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '3'" v-model="item.val" value="3" @change="updateProgress" />
					<label :for="'r' + index + '3'">{{ answers.nad[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '4'" v-model="item.val" value="4" @change="updateProgress" />
					<label :for="'r' + index + '4'">{{ answers.a[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '5'" v-model="item.val" value="5" @change="updateProgress" />
					<label :for="'r' + index + '5'">{{ answers.sa[lang] }}</label>
				</p>
			</div>
			<div v-else class="selections hasColor">
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '0'" v-model="item.val" value="0" @change="updateProgress" />
					<label :for="'r' + index + '0'">{{ answers.na[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '1'" v-model="item.val" value="5" @change="updateProgress" />
					<label :for="'r' + index + '1'">{{ answers.sd[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '2'" v-model="item.val" value="4" @change="updateProgress" />
					<label :for="'r' + index + '2'">{{ answers.d[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '3'" v-model="item.val" value="3" @change="updateProgress" />
					<label :for="'r' + index + '3'">{{ answers.nad[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '4'" v-model="item.val" value="2" @change="updateProgress" />
					<label :for="'r' + index + '4'">{{ answers.a[lang] }}</label>
				</p>
				<p @click="item.unanswered = false">
					<input type="radio" :name="index" :id="'r' + index + '5'" v-model="item.val" value="1" @change="updateProgress" />
					<label :for="'r' + index + '5'">{{ answers.sa[lang] }}</label>
				</p>
			</div>
		</div>

		<div class="submit">
			<button @click="checkscore">Submit</button>
		</div>

		<div class="score_box" v-show="scorebox">
			<p>
				As a reminder, this is a reflection tool for
				<a href="https://monotropism.org/" target="_blank" rel="noopener noreferrer">monotropism</a>,
				an attention style often associated with Autism, not a diagnostic assessment. For more information, visit
				<a href="https://monotropism.org/" target="_blank" rel="noopener noreferrer">https://monotropism.org/</a>.
			</p>
			<br />
			<p><strong>Monotropism Score:</strong> {{ score }} / 235</p>
			<p><strong>Your Average:</strong> {{ avg }}</p>
			<br />

			<p v-if="avg >= 3.91">
				<a href="https://monotropism.org/im-monotropic-now-what/" target="_blank" rel="noopener noreferrer">I'm Monotropic, Now What?</a>
			</p>
			<br />
			<p v-html="scoreQuote"></p>
			<br />
			<p>For visual reference based on the original study, the arrow points to where your score sits on their chart:</p>
			<div style="position: relative; display: none">
				<img ref="image" src="./assets/mq.png" alt="Scale Image" style="width: 100%" @load="drawArrow" />
				<div ref="arrow" class="arrow"><i class="gg-arrow-long-up-c"></i></div>
				<div ref="arrowdot" class="arrow dot">•</div>
			</div>

			<div>
				<canvas ref="canvas" style="width: 100%"></canvas>
			</div>
			<p>Note: Only the X axis shows data, offering a rough visual placement of where your score sits on the 1 to 5 scale.</p>
		</div>

		<div class="score_box" v-show="errorbox">
			<p v-html="scoreQuote"></p>
		</div>
	</div>

	<div class="progress" :style="{ width: progressWidth, backgroundColor: '#663399' }"></div>
</template>

<style scoped>
.question {
	padding: 1.5em 0;
	font-size: large;
}
.selections {
	display: flex;
	flex-wrap: nowrap;
	padding-bottom: 2em;
	border-bottom: 1px dotted rgba(145, 117, 167, 0.4);
}
.selections > p {
	flex: 1;
	display: flex;
	flex-direction: column-reverse;
	align-items: center;
	text-align: center;
	border: 1px solid rgba(145, 117, 167, 0.5);
	border-radius: 0.5em;
	margin: 0.2em;
	padding: 0.4em 0.2em;
	justify-content: space-between;
}

.hasColor > p:nth-child(1) {
	background-color: rgba(145, 117, 167, 0.08);
}
.hasColor > p:nth-child(2) {
	background-color: rgba(102, 51, 153, 0.08);
}
.hasColor > p:nth-child(3) {
	background-color: rgba(102, 51, 153, 0.14);
}
.hasColor > p:nth-child(4) {
	background-color: rgba(145, 117, 167, 0.18);
}
.hasColor > p:nth-child(5) {
	background-color: rgba(102, 51, 153, 0.24);
}
.hasColor > p:nth-child(6) {
	background-color: rgba(102, 51, 153, 0.34);
}

.selections > p > label {
	display: block;
	width: 100%;
	cursor: pointer;
}
.selections > p > input {
	cursor: pointer;
	margin: 0.4em 0 0 0;
}

.submit {
	display: flex;
	flex-direction: column;
	justify-content: center;
	padding: 2em;
}
.submit > button {
	padding: 1em 2em;
	border-radius: 0;
	border-style: none;
	background-color: #663399;
	color: #fff;
	font-weight: 700;
	text-transform: uppercase;
	cursor: pointer;
}
.submit > button:hover {
	background-color: #9175a7;
}

.questions {
	margin-bottom: 4em;
}

.progress {
	position: fixed;
	left: 0;
	bottom: 0;
	height: 1rem;
}

.arrow {
	position: absolute;
	transform: translate(-50%, -150%);
}
.dot {
	color: #663399;
	position: absolute;
	transform: translate(-50%, -162%);
	font-size: 2.5rem;
}
.gg-arrow-long-up-c {
	color: #663399;
	box-sizing: border-box;
	position: relative;
	display: block;
	transform: scale(3);
	border-right: 2px solid transparent;
	border-left: 2px solid transparent;
	border-bottom: 4px solid transparent;
	box-shadow: inset 0 0 0 2px;
	height: 24px;
	width: 6px;
}
.gg-arrow-long-up-c::after,
.gg-arrow-long-up-c::before {
	content: "";
	display: block;
	box-sizing: border-box;
	position: absolute;
}
.gg-arrow-long-up-c::after {
	width: 6px;
	height: 6px;
	border-top: 2px solid;
	border-left: 2px solid;
	transform: rotate(45deg);
	top: 0;
	left: -2px;
}
.gg-arrow-long-up-c::before {
	width: 6px;
	height: 6px;
	border: 2px solid;
	border-radius: 8px;
	bottom: -4px;
	left: -2px;
}

canvas {
	border: 1px solid #663399;
}

.unanswered {
	background-color: rgba(145, 117, 167, 0.15);
}

@media only screen and (max-width: 600px) {
	.selections {
		flex-direction: column;
	}
	.selections > p {
		flex-direction: row;
		align-items: center;
		text-align: center;
	}
	.selections > p > input {
		margin: 0 0 0 1rem;
	}
	.arrow {
		transform: translate(-50%, -80%);
	}
	.dot {
		transform: translate(-50%, -130%);
		font-size: 1rem;
	}
	.gg-arrow-long-up-c {
		transform: scale(1, 0.8);
	}
}
</style>
